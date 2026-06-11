# Research: sources/bpf-next/drivers/cxl/core/region.c

Source group: `group-001254-176b1ceb718d`
Grouped report: `Docs/researches/groups/group-001254-176b1ceb718d_research.md`

## `sources/bpf-next/drivers/cxl/core/region.c`
- Purpose: full CXL region lifecycle manager covering sysfs configuration, region assembly, decoder attachment, commit/reset sequencing, address translation, poison tooling, and region probing.
- Important symbols/configuration: `struct cxl_region_params` state is driven through `CXL_CONFIG_*`; sysfs attributes expose `uuid`, `commit`, interleave geometry, HPA resource, targets, performance coordinates, and lock state; `cxl_region_driver` binds committed regions to pmem/dax backends.
- Key flows: user-defined regions use `create_*_region`, set interleave + size, attach `targetN`, then `commit`; autodiscovery uses `cxl_add_to_region()` and `construct_region()`; `cxl_region_setup_targets()` programs switch/endpoint target lists; `cxl_region_decode_commit()` and `cxl_region_decode_reset()` drive hardware commit/rollback.
- Address translation: `cxl_calculate_dpa_offset()`, `cxl_calculate_position()`, `cxl_calculate_hpa_offset()`, `cxl_dpa_to_hpa()`, and `region_offset_to_dpa_result()` implement SPA/HPA/DPA conversion, including special handling for unaligned MOD3 interleaves and optional root translation callbacks.
- Dependencies: ports/decoders from `port.c`, memregion/resource APIs, node and memory-tier notifiers, poison mailbox helpers, debugfs, and pmem/dax bridge creation via `region_pmem.c` / `region_dax.c`.
- Integration role: this is the policy center for mapping endpoint DPA allocations into system-visible CXL regions and turning committed regions into downstream device instances.
- Risks: very stateful and lock-heavy (`cxl_rwsem.region` plus `cxl_rwsem.dpa`); autodiscovery temporarily exposes staged targets; ordering rules for decoder IDs and HPA monotonicity are strict; address translation has several edge cases around normalized addressing, MOD3 interleave, cache aliases, and root translation callbacks.
- Study notes: start with `cxl_region_attach()`, `cxl_port_attach_region()`, and `cxl_region_setup_targets()` for topology assembly, then read the translation helpers as a separate subsystem.
