# Research: sources/bpf-next/include/linux/netfilter_ipv4.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter_ipv4.h`
- Purpose: IPv4-specific netfilter routing and checksum helpers.
- Key symbols: `ip_rt_info`, `ip_route_me_harder()`, `nf_ip_checksum()`, `nf_ip_route()`.
- Dependencies/integration: used by IPv4 targets/helpers that need reroute-after-modify or packet checksum validation.
- Risks/study notes: under `!CONFIG_INET`, helpers return stub values like `0` or `-EOPNOTSUPP`, so callers must branch safely.
