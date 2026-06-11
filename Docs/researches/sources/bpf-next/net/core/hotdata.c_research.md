# Research: sources/bpf-next/net/core/hotdata.c

Source group: `group-004048-0d449f8275ac`
Grouped report: `Docs/researches/groups/group-004048-0d449f8275ac_research.md`

## `sources/bpf-next/net/core/hotdata.c`
Purpose: definition of globally hot networking tuning/state storage. Important symbols: exported `net_hotdata` is cacheline-aligned and initializes `offload_base` plus key runtime defaults such as `gro_normal_batch`, `netdev_budget`, `netdev_budget_usecs`, backlog/qdisc weights, `sysctl_max_skb_frags`, and memory reserves; `net_aligned_data` is also defined here. Dependencies/config: feeds multiple net/core fast paths that read shared tunables and the offload handler list. Integration role: single storage site for hot-path mutable configuration used by GRO/GSO, RX backlog, qdisc, and memory-accounting code. Risks/study notes: this file is mostly data, but changes here alter global networking behavior and performance defaults everywhere.
