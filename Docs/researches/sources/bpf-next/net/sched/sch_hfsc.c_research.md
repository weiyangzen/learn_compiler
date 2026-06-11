# Research: sources/bpf-next/net/sched/sch_hfsc.c

Source group: `group-004133-5ad1857e2094`
Grouped report: `Docs/researches/groups/group-004133-5ad1857e2094_research.md`

## `sources/bpf-next/net/sched/sch_hfsc.c`
Purpose: implements `hfsc`, a hierarchical classful scheduler using service curves for realtime, link-sharing, and upper-limit guarantees.

- The core model is `struct hfsc_class`, which embeds class hierarchy, child qdisc, filter block, statistics, RB-tree membership for eligible/deadline and virtual-time scheduling, and internal/runtime service curve state. `struct hfsc_sched` holds the root class, class hash, eligible tree, default class, and watchdog.
- Service-curve math is explicit and self-contained: `internal_sc`, `runtime_sc`, conversion helpers (`m2sm`, `m2ism`, `d2dx`, `sc2isc`), and runtime projection/update helpers (`rtsc_x2y`, `rtsc_y2x`, `rtsc_min`).
- Scheduling has two modes. Realtime uses `eligible` tree ordered by eligible time/deadline (`eltree_*`), while link-sharing walks per-parent `vt_tree`/`cf_tree` via virtual time and fit time (`vttree_*`, `cftree_*`). Enqueue activates classes with `init_ed()`/`init_vf()`, dequeue selects realtime if possible else link-sharing, then updates curve state with `update_ed()`/`update_vf()`.
- Class management is large: `hfsc_change_class()` creates or updates classes and service curves, allocates default child `pfifo` qdiscs, sets estimators, and forces parent upgrade from pure RT to fair-service capable mode when inner classes are introduced.
- Dependencies include generic class hash APIs, tc filter blocks, qdisc watchdogs, and heavy use of 64-bit arithmetic for service-curve timing.
- Risks: this is mathematically and structurally dense. Correctness depends on RB-tree membership invariants, curve updates on first enqueue vs post-dequeue, and level/period bookkeeping (`cl_vtperiod`, `cl_parentperiod`, `cl_cvtmin`, `cl_cvtoff`). Misconfiguration can also silently alter parent scheduling semantics via `hfsc_upgrade_rt()`.
- Study notes: read the service-curve helpers first, then class activation/update paths, then `hfsc_dequeue()`. It is the most algorithmically specialized scheduler in this subset.
