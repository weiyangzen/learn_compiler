# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_ttm_sys_mgr.h

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_ttm_sys_mgr.h`
- Purpose: public init declaration for the TT/system-memory manager.
- Important symbols: `xe_ttm_sys_mgr_init(struct xe_device *xe)`.
- Dependencies/integration: included where the driver wires up memory managers during device init.
- Risks/study notes: no exposed teardown API because lifetime is DRM-managed.
