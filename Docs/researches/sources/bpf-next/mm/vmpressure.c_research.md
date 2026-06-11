# Research: sources/bpf-next/mm/vmpressure.c

Source group: `group-004021-6e24547cb94a`
Grouped report: `Docs/researches/groups/group-004021-6e24547cb94a_research.md`

## `sources/bpf-next/mm/vmpressure.c`
Purpose: computes and reports memory pressure from reclaim efficiency. It converts scanned-vs-reclaimed activity in reclaim paths into low/medium/critical pressure levels, notifies memcg listeners via `eventfd`, and exposes a lighter-weight in-kernel pressure signal for socket memory handling.

Important symbols/configuration:
- Tunables/constants: `vmpressure_win` (window size, `SWAP_CLUSTER_MAX * 16`), `vmpressure_level_med` (`60`), `vmpressure_level_critical` (`95`), `vmpressure_level_critical_prio`.
- Levels/modes: `enum vmpressure_levels` (`LOW`, `MEDIUM`, `CRITICAL`), `enum vmpressure_modes` (`default`, `hierarchy`, `local`) with user-facing string tables.
- Core calculations: `vmpressure_calc_level()` derives percentage pressure from `scanned` and `reclaimed`; `vmpressure_level()` maps percentage to severity.
- Event delivery: `struct vmpressure_event`, `vmpressure_event()`, `vmpressure_work_fn()`, parent walk via `vmpressure_parent()`.
- Public APIs: `vmpressure()`, `vmpressure_prio()`, `vmpressure_register_event()`, `vmpressure_unregister_event()`, `vmpressure_init()`, `vmpressure_cleanup()`.

Dependencies and interactions:
- Built around memcg integration: `memcg_to_vmpressure`, `vmpressure_to_memcg`, `parent_mem_cgroup`, `mem_cgroup_set_socket_pressure`, `mem_cgroup_disabled`, `mem_cgroup_is_root`.
- Reclaim path inputs come from vmscan (`gfp`, `scanned`, `reclaimed`, `prio`); filtering intentionally ignores pressure userland cannot realistically mitigate.
- User notifications use `eventfd`; async propagation is via `work_struct`.
- Synchronization is split between `sr_lock` for scan/reclaim counters and `events_lock` for subscription list management.

Risks and sharp edges:
- The signal is heuristic, windowed, and intentionally lossy; small reclaim bursts or non-LRU reclaim effects can distort perceived pressure.
- `reclaimed >= scanned` collapses to low pressure, explicitly tolerating reclaim sources like slab shrinkers that are not paired with scan increments.
- Tree mode and local mode have subtly different propagation semantics; ancestor delivery is filtered by both `ancestor` and `signalled` state.
- `vmpressure_prio()` can force critical pressure based only on reclaim depth, independent of measured reclaim ratio.

Study notes:
- There are two accounting modes inside `vmpressure()`: subtree/userland reporting (`tree=true`, async work, ancestor propagation) and local in-kernel signaling (`tree=false`, no eventfd walk, socket-pressure hint only).
- Registration parsing accepts `"low|medium|critical[,default|hierarchy|local]"`, bounded by `MAX_VMPRESSURE_ARGS_LEN`.
- The work function clears `tree_scanned/tree_reclaimed` under lock, computes one level, then walks up parents delivering filtered notifications.
