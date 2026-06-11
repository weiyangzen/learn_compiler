# Research: sources/bpf-next/net/sched/Kconfig

Source group: `group-004128-b95cbd82e8f6`
Grouped report: `Docs/researches/groups/group-004128-b95cbd82e8f6_research.md`

## `sources/bpf-next/net/sched/Kconfig`
- Purpose: top-level traffic-control configuration surface for schedulers, classifiers, ematches, and actions under `NET_SCHED`.
- Important symbols/configuration: `NET_SCHED` root; scheduler toggles like `NET_SCH_*`; classifier/action toggles `NET_CLS`, `NET_EMATCH`, `NET_CLS_ACT`; visible newer surfaces include `NET_SCH_BPF`, `NET_ACT_CT`, `NET_ACT_GATE`, `NET_TC_SKB_EXT`; `NET_SCH_DEFAULT` selects default qdisc via `DEFAULT_NET_SCH`.
- Dependencies: many options select lower-level capabilities (`NET_XGRESS`, `SKB_EXTENSIONS`, `NF_CONNTRACK_*`, `BPF_SYSCALL`, `DEBUG_INFO_BTF`, etc.) and directly drive object selection in `net/sched/Makefile`.
- Integration role: this file defines which tc subsystems are compiled, modularized, and exposed to userspace.
- Risks: dependency combinatorics are significant; some features are conditionally visible only with specific networking, BPF, or netfilter stacks; module names in help text must match Makefile outputs.
- Study notes: use this file to map feature names to `CONFIG_` symbols before reading any `act_*.c` or `sch_*.c` implementation.
