# Research: sources/bpf-next/net/mptcp/mib.c

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mptcp/mib.c`
- Purpose: defines the printable MPTCP SNMP-style counter names and exports `/proc`-style sequence output aggregation.
- Important symbols/config: `mptcp_snmp_list[]` maps user-visible names to `enum linux_mptcp_mib_field`; `mptcp_mib_alloc()` lazily allocates per-CPU stats storage; `mptcp_seq_show()` prints the names and current totals.
- Dependencies: SNMP helper APIs, `struct net->mib.mptcp_statistics`, and the enum in `mib.h`.
- Integration role: observability/reporting surface for many events emitted across the subsystem.
- Risks/study notes: lazy allocation means all increment macros must tolerate `NULL`; the published counter order is ABI-like for procfs consumers and should remain stable.
