# Research: sources/bpf-next/net/tipc/sysctl.c

Source group: `group-004151-a8cc52c5ae6e`
Grouped report: `Docs/researches/groups/group-004151-a8cc52c5ae6e_research.md`

## `sources/bpf-next/net/tipc/sysctl.c`
Registers the TIPC sysctl table under `net/tipc`, exposing runtime knobs for receive memory, named-message timeout, socket trace filter tuple, optional crypto limits, and broadcast retransmit-unicast behavior. The file is small but important because it binds global variables like `sysctl_tipc_rmem` and `sysctl_tipc_sk_filter` to stable procfs/sysctl ABI.

Dependencies are `core.h`, `trace.h`, `crypto.h`, `bcast.h`, and the kernel sysctl framework. Study note: most validation is delegated to generic handlers (`proc_dointvec_minmax`, `proc_doulongvec_minmax`), so semantic correctness of these knobs lives elsewhere.
