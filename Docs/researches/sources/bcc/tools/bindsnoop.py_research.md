# Research: sources/bcc/tools/bindsnoop.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tools/bindsnoop.py`
- Purpose: traces IPv4/IPv6 `bind()` calls and reports address, port, protocol, relevant socket options, interface binding, and optionally aggregates counts.
- Important symbols/configuration: BPF maps `currsock`, `ipv4/ipv6_count`; entry/return split stores `struct socket *` by TID; `union bind_options` decodes `freebind`, `transparent`, `bind_address_no_port`, `reuseaddr`, `reuseport`; container filters are injected by `filter_by_containers(args)`.
- Dependencies: `bcc.BPF`, `bcc.containers`, `bcc.utils.printb`, socket constants, `inet_ntop`, kernel `inet_bind` / `inet6_bind`.
- Integration role: production-grade tool with both trace and count modes, dynamic source substitution for filters, and kernel-structure field decoding.
- Risks: reads several kernel bitfields via layout-dependent pointer arithmetic; kernel struct drift is the main hazard. Count and trace paths share one source template, increasing complexity.
- Study notes: a strong example of how BCC tools work around inaccessible bitfields and cross-version struct differences.
