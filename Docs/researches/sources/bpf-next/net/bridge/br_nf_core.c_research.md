# Research: sources/bpf-next/net/bridge/br_nf_core.c

Source group: `group-004040-5d0ac8624c15`
Grouped report: `Docs/researches/groups/group-004040-5d0ac8624c15_research.md`

## `sources/bpf-next/net/bridge/br_nf_core.c`
- Purpose: provides the minimal fake `dst`/`rtable` objects bridge netfilter code needs so bridged packets can satisfy IP/netfilter expectations without normal routing state.
- Important symbols/config: `fake_dst_ops`, `br_netfilter_rtable_init()`, `br_nf_core_init()`, `br_nf_core_fini()`. The fake ops implement only stub behavior plus MTU reporting.
- Dependencies/integration/risk notes: used only when bridge netfilter support is built (`br_private.h` gates it with `CONFIG_BRIDGE_NETFILTER`). The implementation is intentionally skeletal; if a future netfilter path expects richer route semantics, this file is a likely fault line.
