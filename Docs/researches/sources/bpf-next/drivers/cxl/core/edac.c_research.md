# Research: sources/bpf-next/drivers/cxl/core/edac.c

Source group: `group-001253-40bdafa203ae`
Grouped report: `Docs/researches/groups/group-001253-40bdafa203ae_research.md`

## `sources/bpf-next/drivers/cxl/core/edac.c`
- Implements CXL-to-EDAC bridging for device/region RAS features: patrol scrub, DDR5 ECS, memory sparing, and soft PPR. The top-level entry points are `devm_cxl_memdev_edac_register()` and `devm_cxl_region_edac_register()`, which build `struct edac_dev_feature[]` and register them with `edac_dev_register()`.
- Important symbols are the per-feature contexts (`cxl_patrol_scrub_context`, `cxl_ecs_context`, `cxl_mem_sparing_context`, `cxl_ppr_context`), the feature UUID lookups via `cxl_feature_info(to_cxlfs(...), ...)`, and the EDAC op tables (`cxl_ps_scrub_ops`, `cxl_ecs_ops`, `cxl_*_sparing_ops`, `cxl_sppr_ops`). Maintenance-style repair actions funnel through `cxl_perform_maintenance()`.
- Integration depends on mailbox feature helpers from `features.c` (`cxl_get_feature()`, `cxl_set_feature()`), mailbox transport from `mbox.c` (`cxl_internal_send_cmd()` indirectly), topology/DPA locks from `hdm.c` (`cxl_rwsem.region`, `cxl_rwsem.dpa`), and cached event records (`cxl_store_rec_*()` consumers) to validate in-use repair requests against current-boot error evidence.
- Risks/study notes: region scrub reads aggregate `min_cycle` across targets but otherwise return the last target’s `cap/cycle/flags`, so mixed-device regions are only partially normalized; ECS helpers do not visibly bounds-check `fru_id` against `num_media_frus`; repair record caches are capped (`200`) and aged out (`10` days), keyed only by DPA, so older or duplicate-location evidence is intentionally discarded; mutable operations require `CAP_SYS_RAWIO`.
