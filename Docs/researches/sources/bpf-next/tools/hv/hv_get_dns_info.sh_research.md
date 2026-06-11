# Research: sources/bpf-next/tools/hv/hv_get_dns_info.sh

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/hv/hv_get_dns_info.sh`
- Minimal helper that prints nameserver values from `/etc/resolv.conf` using `awk`. `hv_kvp_daemon` consumes the output as semicolon-joined DNS entries.
- Dependencies are only `/etc/resolv.conf` and a POSIX shell/awk environment. This keeps the daemon itself distro-agnostic for DNS discovery.
- Risk: it reflects resolver state, not necessarily per-interface DNS or NetworkManager profile state.
