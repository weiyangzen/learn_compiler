# Research: sources/bpf-next/kernel/cgroup/dmem.c

Source group: `group-003909-a617b8f7e85b`
Grouped report: `Docs/researches/groups/group-003909-a617b8f7e85b_research.md`

## `sources/bpf-next/kernel/cgroup/dmem.c`
- Purpose: controller for device-memory (“dmem”) capacity and per-cgroup min/low/max protection, modeled around per-region accounting.
- Important symbols/configuration: region object `struct dmem_cgroup_region`, per-cgroup state `struct dmemcg_state`, per-region-per-cgroup pool `struct dmem_cgroup_pool_state`; global registry `dmem_cgroup_regions` protected by `dmemcg_lock`; charge APIs `dmem_cgroup_try_charge()`, `dmem_cgroup_uncharge()`, region lifecycle APIs `dmem_cgroup_register_region()` / `dmem_cgroup_unregister_region()`, cftypes `capacity/current/min/low/max`, subsystem `dmem_cgrp_subsys`.
- Dependencies: cgroup core CSS lifecycle, page-counter infrastructure for hierarchical limits/protection, RCU list traversal, refcount/kref for lifetime management, kernel parsers (`memparse`), seq_file/kernfs I/O.
- Integration role: external device-memory producers register named regions, then charge current task’s dmem cgroup through exported APIs; userspace manages policy through cgroup files.
- Risks: lifetime is intricate because regions and pools are jointly protected by RCU, `kref`, and pool refs; pools may be lazily created up the hierarchy and later “initialized” in a second pass; unregister must prevent new pool creation via `unregistered`; write paths parse multi-line `<region> <limit>` input and fail hard on unknown region names.
- Study notes: unlike simple counters, this controller uses `page_counter_calculate_protection()` to support eviction decisions via `dmem_cgroup_state_evict_valuable()`; “current cgroup” references are intentionally transferred across successful charge paths.
