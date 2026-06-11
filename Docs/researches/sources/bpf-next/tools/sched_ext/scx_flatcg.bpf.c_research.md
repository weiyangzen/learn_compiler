# Research: sources/bpf-next/tools/sched_ext/scx_flatcg.bpf.c

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/scx_flatcg.bpf.c`
This is the most algorithmically rich scheduler in the subset: it flattens hierarchical cgroup weights into single-layer virtual-time scheduling by maintaining per-cgroup state in cgroup storage, a global rb-tree of runnable cgroups (`cgv_tree`), per-task storage for bypass accounting, and per-CPU current-cgroup context. Key behaviors are hierarchical active-weight propagation, `hweight` caching with generation invalidation, cgroup DSQ-per-cgroup scheduling, fallback handling for custom affinities, and precise/approximate charging via `cvtime_delta` and `tvtime_now`. It integrates deeply with cgroup kfuncs, task/cgroup local storage, BPF rbtree/list-like primitives, DSQ APIs, and the shared stats enum in `scx_flatcg.h`. Risks are synchronization and fairness complexity: comments explicitly call out opportunistic races, thundering-herd unfairness, and the inability to directly remove exited cgroups from the rb-tree except lazily during dispatch.
