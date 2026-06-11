# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/inc/amdgpu_pm.h

Source group: `group-001581-cfb63d7282f0`
Grouped report: `Docs/researches/groups/group-001581-cfb63d7282f0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/inc/amdgpu_pm.h`
This header defines the generic PM sysfs attribute framework used by `amdgpu_pm.c`.

Important symbols/configuration:
- Attribute flags: `ATTR_FLAG_BASIC`, `ATTR_FLAG_ONEVF`, masks for type/mode selection.
- Attribute state enum: `ATTR_STATE_UNSUPPORTED` / `ATTR_STATE_SUPPORTED`.
- Stable attribute ID enum `amdgpu_device_attr_id`, used with `DEVICE_ATTR_IS(...)` pattern in `amdgpu_pm.c`.
- Metadata structs: `struct amdgpu_device_attr` and `struct amdgpu_device_attr_entry`.
- Helper macros: `AMDGPU_DEVICE_ATTR_RW`, `AMDGPU_DEVICE_ATTR_RO`, and the underlying `__AMDGPU_DEVICE_ATTR`.

Dependencies and integration:
- This is the schema for populating `amdgpu_device_attrs[]` in `amdgpu_pm.c`.
- It ties Linux `device_attribute` objects to AMDGPU-specific flags, IDs, and dynamic update callbacks.
- Also declares PM sysfs/debugfs lifecycle entry points.

Risks:
- The enum IDs and attribute table names must stay synchronized; `DEVICE_ATTR_IS()` comparisons depend on exact naming.
- The macros assume `amdgpu_get_<name>` / `amdgpu_set_<name>` symbol conventions, so renames are brittle.

Study notes:
- This file is best read alongside `amdgpu_pm.c`; on its own it defines the metadata model, not the behavior.
