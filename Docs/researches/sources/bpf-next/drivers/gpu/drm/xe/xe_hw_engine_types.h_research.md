# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_types.h

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_types.h`
- Purpose: canonical engine-class/engine-ID enums and persistent engine/class/fence snapshot types.
- Important symbols/configuration: `enum xe_engine_class`, `enum xe_hw_engine_id` masks, `XE_HW_ENGINE_MAX_INSTANCE`; `struct xe_hw_engine_class_intf` stores tunable/default scheduler props; `struct xe_hw_engine` carries GT, MMIO, forcewake, IRQ, whitelist/register-save data, class interface, and engine-group pointer; `struct xe_hw_engine_snapshot` is the minimal snapshot payload.
- Dependencies/integration: foundational type header for engine init, sysfs tuning, submission, snapshots, and grouping.
- Risks/study notes: engine ID ordering and bitmask macros are baked into fuse handling and engine masks; snapshot type currently stores only high-level metadata, not raw register dumps.
