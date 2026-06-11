# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/base.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/base.c`
- Purpose: OMAP DSS core device/component registry and graph-walking logic.
- Important symbols/deps: global `omapdss_devices_list`, `omapdss_device_register/unregister/get/put/find_device_by_node/next_output/connect/disconnect`, component graph walkers `omapdss_walk_device()`, `omapdss_gather_components()`, `omapdss_stack_is_ready()`.
- Integration/risk/study notes: this file glues DT graph discovery to runtime component readiness. It mixes list-based device tracking with OF graph traversal, so lifecycle/refcount correctness and avoiding duplicate traversal are the main study areas.
