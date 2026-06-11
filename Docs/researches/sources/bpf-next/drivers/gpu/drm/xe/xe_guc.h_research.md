# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc.h

Source group: `group-001836-9112b0721518`
Grouped report: `Docs/researches/groups/group-001836-9112b0721518_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc.h`
- Public GuC control surface exposing init/load/reset/runtime APIs plus MMIO send helpers and small version utilities.
- Important symbols are the version macros (`MAKE_GUC_VER*`, `GUC_SUBMIT_VER`, `GUC_FIRMWARE_VER_AT_LEAST`), conversion helpers (`guc_to_gt()`, `guc_to_xe()`), and the engine-class mapping in `xe_engine_class_to_guc_class()`.
- This header is mostly a contract layer for `xe_guc.c`; study it as the entry point for how other modules call into GuC services without re-reading the large implementation file.
