# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_device_types.h

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_device_types.h`
Purpose: master type definition header for `struct xe_device`, embedded `intel_device_info`, `struct xe_file`, and device-wide constants/macros. Important symbols/config: version helpers (`GRAPHICS_VER*`, `IS_DGFX`), topology limits (`XE_MAX_TILES_PER_DEVICE`, `XE_MAX_GT_PER_TILE`, `XE_MAX_ASID`), `enum xe_wedged_mode`, the huge `xe_device` substructures for IRQ, TTM, SR-IOV, USM, pinned BOs, PAT, D3cold, PM, HECI/GSC, late bind, OA, PMU, RAS, validation, and test hooks. Dependencies/integration: aggregates many subsystem type headers (`xe_*_types.h`) and is the central ABI between nearly every Xe subsystem. Risks/study notes: many feature flags are packed bitfields inside `info`, so layout and initialization order matter; comments document locking and intended ownership for many substructures and are important for understanding concurrency; file-private display-compat fields at the bottom are transitional technical debt.
