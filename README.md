# Ansible playbook for home server

To install the latest Ansible version, follow the [official](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html) instructions.

To execute the playbook:
```
# do not skip the comma at the end of the fully qualified domain name
$ ansible-playbook -i "[FQDN]," [--vault-password-file VAULT_KEY] [--private-key PRIVATE_KEY_FILE] [-u REMOTE_USER] site.yml
```

Run only a specific area using tags (`common`, `automatic-updates`, `cockpit`,
`podman`, `cloudflared`, `home-assistant`, `qbittorrent`, `plex`, `nfs`,
`firewall`, `container-backup`):
```
$ ansible-playbook -i hosts.yml --vault-password-file vault-key site.yml --tags plex
```

To work with encrypted variable files:
```
$ ansible-vault encrypt --vault-password-file [vault-key] [filename]

$ ansible-vault decrypt --vault-password-file [vault-key] [filename]
```
