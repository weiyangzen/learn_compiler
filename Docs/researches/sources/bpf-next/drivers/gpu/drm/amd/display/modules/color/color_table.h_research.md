# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/color_table.h

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/color_table.h`
Purpose: shared constants and API for cached color tables.

Important symbols/configuration: LUT geometry constants (`NUM_PTS_IN_REGION`, `NUM_REGIONS`, `MAX_HW_POINTS`), `enum table_type`, and getters/setter prototypes.

Dependencies/integration: included by `color_gamma.h`/`.c`; `MAX_HW_POINTS` defines the hardware LUT/distributed-point granularity used throughout the color module.

Risks: only two table types are supported; callers must coordinate init-state themselves.

Study notes: this header is the size/config anchor for the module’s distributed-point math.
