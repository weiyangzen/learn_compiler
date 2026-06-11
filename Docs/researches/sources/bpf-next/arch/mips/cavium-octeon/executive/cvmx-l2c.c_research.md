# Research: sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-l2c.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-l2c.c`
- Purpose: Octeon L2 cache control library covering way partitioning, performance counters, line/region lock/unlock, flush, and tag inspection.
- Important symbols: partition APIs `cvmx_l2c_get/set_core_way_partition()`, `cvmx_l2c_get/set_hw_way_partition()`; perf APIs `cvmx_l2c_config_perf()` / `read_perf()`; lock/flush APIs `cvmx_l2c_lock_line()`, `lock_mem_region()`, `flush()`, `unlock_line()`, `unlock_mem_region()`, `flush_line()`; tag/introspection helpers `cvmx_l2c_get_tag()`, `cvmx_l2c_address_to_index()`, `get_num_sets()`, `get_num_assoc()`.
- Dependencies/integration: depends on Octeon CSR access, cache op macros, model detection, and an internal spinlock because some operations temporarily assign the current core as L2 debug core.
- Risks: many paths are model-specific, especially CN63XX vs earlier chips; debug-core/tag-reading sequences disable interrupts and use inline assembly/cache ops; lock/unlock semantics differ by model and return values are subtle.
- Study notes: this file is a strong ABI/hardware boundary; comments around tag layouts, aliasing, and fuse-based associativity reduction are key for understanding correctness.
