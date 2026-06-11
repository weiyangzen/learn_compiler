# Research: sources/bpf-next/include/uapi/linux/snmp.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/snmp.h`
- Purpose: enumerates kernel MIB counter indices for IP, ICMP, ICMPv6, TCP, UDP, Linux-private, XFRM, and TLS stats.
- Important symbols/config: many `*_MIB_*` enums plus max markers like `__TCP_MIB_MAX`, `__LINUX_MIB_MAX`, `__LINUX_MIB_TLSMAX`.
- Dependencies/integration: kernel stat tables and procfs/snmp exporters depend on stable index order rather than named structs.
- Risks: enum order is ABI-like for any table indexed by these constants; comments note some fast-path counters are intentionally grouped for cache locality, so reordering matters.
- Study notes: this header is an index catalog, not a wire format; understanding it helps map `/proc/net/snmp` style counters to internal names.
