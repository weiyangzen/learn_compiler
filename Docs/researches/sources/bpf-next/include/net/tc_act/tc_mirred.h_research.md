# Research: sources/bpf-next/include/net/tc_act/tc_mirred.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_mirred.h`
Purpose: tc mirror/redirect action state. Important symbols: `struct tcf_mirred`, `tcfm_eaction`, `tcfm_blockid`, `tcfm_dev`, tracker/list fields, type predicates for ingress/egress mirror vs redirect, and `tcf_mirred_dev()`. Dependencies/integration: relies on `net_device`, rtnl-protected dereference, tc action core, and block-level offload/redirection concepts. Risks/study notes: device lifetime is explicit (`netdevice_tracker` + RCU), and behavior pivots on `tcfm_eaction`; follow both device-based and block-based redirection paths.
