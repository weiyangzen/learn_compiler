# Research: sources/bpf-next/tools/sched_ext/scx_flatcg.h

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/scx_flatcg.h`
Shared definitions for the flatcg scheduler: the fixed-point base `FCG_HWEIGHT_ONE`, the `enum fcg_stat_idx` counter layout, and `struct fcg_cgrp_ctx` fields used in BPF cgroup storage. It is the schema binding the BPF scheduler and userspace reporter. Integration role is ABI-critical because userspace interprets stat indices by this enum order. Risk is low but changes here must stay synchronized with both map consumers and scheduler logic.
