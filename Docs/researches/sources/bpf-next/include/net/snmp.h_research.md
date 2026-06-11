# Research: sources/bpf-next/include/net/snmp.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/snmp.h`
- Purpose: shared kernel SNMP/MIB counter definitions and update macros for networking subsystems.
- Important symbols: `struct snmp_mib`, per-protocol mib structs (`ipstats_mib`, `icmp_mib`, `tcp_mib`, `udp_mib`, `linux_mib`, etc.), declaration macros, and update macros such as `SNMP_INC_STATS`, `SNMP_ADD_STATS64`, `SNMP_UPD_PO_STATS64`.
- Dependencies/integration: depends on per-CPU storage, atomic ops, and `u64_stats_sync`; consumers are network protocol implementations exporting `/proc` stats or related MIBs.
- Risks: 32-bit vs 64-bit handling diverges materially; on 32-bit, 64-bit updates require explicit sync sections and BH disabling. Misusing `__SNMP_*` vs public macros can break preemption/softirq safety.
- Study notes: this header is about counter mechanics more than MIB names. The macro split is important: plain, atomic-long, and 64-bit sync-safe variants are distinct tools.
