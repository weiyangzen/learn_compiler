# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_query.c

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_query.c`
- Purpose: implements the `DRM_XE_DEVICE_QUERY` ioctl family.
- Important symbols: per-query helpers such as `query_engines()`, `query_mem_regions()`, `query_config()`, `query_gt_list()`, `query_hwconfig()`, `query_gt_topology()`, `query_engine_cycles()`, `query_uc_fw_version()`, `query_oa_units()`, `query_pxp_status()`, `query_eu_stall()`, and dispatch table `xe_query_funcs[]`.
- Dependencies/integration: bridges internal driver state to uAPI structs from `xe_drm.h`; uses MMIO/forcewake, TTM managers, OA, topology, firmware version info, and PXP readiness.
- Risks: lots of usercopy/size validation paths; query handlers must exactly match uAPI structure sizes. `query_engine_cycles()` does live MMIO timestamp sampling under forcewake and is unavailable on SR-IOV VFs.
- Study notes: this file is the user-visible capability map. `query_pxp_status()` is the PXP exposure point.
