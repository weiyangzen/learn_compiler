# Research: sources/bpf-next/mm/memory-tiers.c

Source group: `group-004007-2eef6181cc2f`
Grouped report: `Docs/researches/groups/group-004007-2eef6181cc2f_research.md`

## `sources/bpf-next/mm/memory-tiers.c`

Purpose: implements memory-tier objects, node-to-tier assignment, abstract-distance based grouping, demotion target construction, and related sysfs/notifier plumbing for NUMA tiered memory.

- Important symbols/config:
  - Core structs: `memory_tier`, `demotion_nodes`, `node_memory_type_map`.
  - Global registries: `memory_tiers`, `default_memory_types`, `node_memory_types[]`, `default_dram_type`, `node_demotion`.
  - Initialization: `memory_tier_init()` (`subsys_initcall`), `memory_tier_late_init()` (`late_initcall`).
  - Tier management: `find_create_memory_tier()`, `set_node_memory_tier()`, `clear_node_memory_tier()`, `destroy_memory_tier()`.
  - Memory-type API: `alloc_memory_type()`, `put_memory_type()`, `mt_find_alloc_memory_type()`, `init_node_memory_type()`, `clear_node_memory_type()`.
  - Abstract distance API: `register_mt_adistance_algorithm()`, `mt_calc_adistance()`, `mt_set_default_dram_perf()`, `mt_perf_to_adistance()`.
  - NUMA migration helpers under `CONFIG_NUMA_MIGRATION`: `node_is_toptier()`, `node_get_allowed_targets()`, `next_demotion_node()`, `establish_demotion_targets()`.
  - Sysfs: per-tier device attribute `nodelist`; global `/sys/kernel/mm/numa/demotion_enabled` when enabled by config.

- Dependencies/integration:
  - Tied to NUMA node metadata (`pg_data_t->memtier`), memory hotplug notifications, sysfs/device model, and blocking notifier chains.
  - External algorithms/plugins can supply abstract distance through notifier callbacks instead of hardcoded topology rules.
  - Demotion integrates with reclaim/migration policy via exported target-selection helpers and `numa_demotion_enabled`.
  - Uses `node_states`, `find_next_best_node()`, `node_distance()`, and online-memory guards to react to topology changes.

- Integration role:
  - Provides the kernel’s shared tiering model: memory nodes are grouped into distance buckets, exposed as devices, and used to drive demotion/promotion policy.
  - Serves as the coordination point between firmware/device-reported performance, hotplug, and reclaim-time placement decisions.

- Risks:
  - Tier correctness depends on external abstract-distance providers; if none register, code falls back to default DRAM assumptions.
  - DRAM performance-based abstraction can be disabled globally on mismatch (`default_dram_perf_error`), changing policy behavior for later nodes.
  - Demotion tables are updated concurrently with readers; code relies on RCU and “before+disable / disable+after” visibility guarantees rather than full transactional consistency.
  - `next_demotion_node()` uses random selection among equally preferred targets, so behavior is intentionally nondeterministic.
  - Lifetime handling is subtle: `pgdat->memtier` is RCU-managed, while `memory_dev_type` nodes and tier device objects are reference-counted separately.

- Study notes:
  - Start from `memory_tier_init()` and `memory_tier_late_init()` to understand boot-time layering: subsystem registration -> default memtype creation -> assign tiers to nodes -> build demotion graph.
  - `find_create_memory_tier()` groups `memory_dev_type` objects into coarse `MEMTIER_CHUNK_SIZE` distance buckets and registers each bucket as a virtual device.
  - `establish_demotion_targets()` is the main policy routine: clear prior targets, choose preferred nodes from the next-lower tier by best NUMA distance, then derive fallback masks.
  - `folio_use_access_time()` shows the file’s runtime effect on folio metadata reuse when memory tiering mode is active.
  - The hotplug notifier only handles first-memory-added and last-memory-removed cases visible here; node reassignment semantics in other cases are outside this snippet.
