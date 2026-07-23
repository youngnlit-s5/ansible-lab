# ansible-lab

Infrastructure-as-code version of [`docker-lab`](https://github.com/youngnlit-s5/docker-lab):
a control node provisions **two Docker hosts from scratch** and deploys the same
service stack (nginx reverse proxy, private registry, Uptime Kuma, scheduled backups)
with four idempotent roles.

The point of this repo is to show the jump from "I ran some containers on one box"
to **repeatable, declarative provisioning** — the same habit that scales to real fleets.

![topology](docs/topology.svg)

## Roles

| Role | Does |
|---|---|
| `docker` | Installs Docker Engine + Compose plugin from the official repo, enables the service, adds users to the `docker` group |
| `reverse_proxy` | Installs nginx, templates one vhost per site from `proxy_sites`, enables them, reloads on change |
| `registry` | Runs `registry:2` with bcrypt basic-auth + `uptime-kuma`, both bound to localhost |
| `backup` | Templates a backup script and installs a nightly cron job with retention pruning |

## Layout

```
ansible-lab/
├── ansible.cfg
├── requirements.yml          # community.docker, community.general
├── site.yml                  # entry playbook
├── inventory/hosts.ini
├── group_vars/all.yml        # all tunables live here
├── roles/
│   ├── docker/
│   ├── reverse_proxy/
│   ├── registry/
│   └── backup/
└── docs/topology.svg
```

## Usage

```bash
# 1. install collection dependencies
ansible-galaxy collection install -r requirements.yml

# 2. point inventory at your hosts and adjust group_vars/all.yml
$EDITOR inventory/hosts.ini

# 3. dry run (no changes), then apply
ansible-playbook site.yml --check --diff
ansible-playbook site.yml

# target a single layer via tags
ansible-playbook site.yml --tags registry
```

## Idempotence & quality

```bash
ansible-lint            # style + best-practice checks (config in .ansible-lint)
ansible-playbook site.yml            # first run: changed
ansible-playbook site.yml            # second run: ok=... changed=0  ✅ idempotent
```

## Secrets

`registry_password` is a plain default for the lab. In anything real it should be an
Ansible Vault value:

```bash
ansible-vault encrypt_string 'S3cret' --name registry_password
```

## Notes

- `become: true` is set globally in `ansible.cfg`; the SSH user needs passwordless sudo.
- Registry and Kuma are bound to `127.0.0.1` and only exposed through nginx — same
  security posture as the single-host `docker-lab`.
