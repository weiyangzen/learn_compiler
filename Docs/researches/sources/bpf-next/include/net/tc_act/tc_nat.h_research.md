# Research: sources/bpf-next/include/net/tc_act/tc_nat.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_nat.h`
Purpose: tc stateless NAT action parameter carrier. Important symbols: `struct tcf_nat_parms`, `old_addr`, `new_addr`, `mask`, `flags`, `action`, `struct tcf_nat`, `to_tcf_nat()`. Dependencies/integration: minimal tc action wrapper; actual packet rewriting logic is elsewhere. Risks/study notes: only IPv4-style `__be32` addresses are visible here, so scope is narrower than conntrack NAT and should not be conflated with stateful translation.
