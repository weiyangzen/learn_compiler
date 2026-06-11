# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_survivability_mode_types.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_survivability_mode_types.h`
- Purpose: Defines survivability scratch-register indices, mode type, and persistent state container.
- Important symbols/config: `enum scratch_reg`, `enum xe_survivability_type`, and `struct xe_survivability` holding parsed info words, boot status, mode/type, FDO flag, and breadcrumb version.
- Dependencies/integration/risk/study: Embedded in device state and filled by survivability-mode logic. `size` exists in the struct but is not used in the visible code, suggesting reserved/unfinished bookkeeping.
