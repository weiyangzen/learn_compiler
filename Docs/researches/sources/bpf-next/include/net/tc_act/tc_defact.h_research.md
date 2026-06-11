# Research: sources/bpf-next/include/net/tc_act/tc_defact.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_defact.h`
Purpose: generic “default/simple action data blob” carrier. Important symbols: `struct tcf_defact`, `tcfd_datalen`, `tcfd_defdata`, `to_defact()`. Dependencies/integration: only depends on `struct tc_action`; payload semantics are external. Risks/study notes: very little type safety here, so ownership and blob interpretation must be checked in the implementation site.
