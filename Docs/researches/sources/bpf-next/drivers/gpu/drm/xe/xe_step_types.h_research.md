# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_step_types.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_step_types.h`
- Purpose: Defines the canonical stepping enum and per-IP stepping container.
- Important symbols/config: `struct xe_step_info` with `platform/graphics/media/basedie`; `STEP_NAME_LIST` expands A0..J3; `enum xe_step` includes `STEP_NONE`, all named steps, `STEP_FUTURE`, and `STEP_FOREVER`.
- Dependencies/integration/risk/study: Shared data/type layer for stepping logic. The explicit 4-step spacing per letter is important because `xe_step_gmdid_get()` assumes linear GMD_ID encoding.
