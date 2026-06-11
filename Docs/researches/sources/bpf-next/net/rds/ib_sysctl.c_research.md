# Research: sources/bpf-next/net/rds/ib_sysctl.c

Source group: `group-004124-c9965fcd0a1f`
Grouped report: `Docs/researches/groups/group-004124-c9965fcd0a1f_research.md`

## `sources/bpf-next/net/rds/ib_sysctl.c`
- Purpose: runtime tunables for IB queue sizes, unsignaled WR batching, receive allocation cap, and legacy flow-control switch.
- Important symbols: `rds_ib_sysctl_max_send_wr`, `rds_ib_sysctl_max_recv_wr`, `rds_ib_sysctl_max_unsig_wrs`, `rds_ib_sysctl_max_recv_allocation`, `rds_ib_sysctl_flow_control`; registered under `net/rds/ib`.
- Dependencies/integration/risks: used by send/recv initialization and throttling paths; comment explicitly says `flow_control` sysctl currently does nothing for compatibility, which is a likely operator trap.
