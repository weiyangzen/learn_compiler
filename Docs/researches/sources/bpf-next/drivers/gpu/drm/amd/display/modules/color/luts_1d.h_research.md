# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/luts_1d.h

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/luts_1d.h`
Purpose: structs for 1D LUT point generation/output formatting.

Important symbols/configuration: `struct point_config`, `struct lut_point`, and `struct pwl_1dlut_parameter` containing 34 curve points, 2 point configs, 256 resulting LUT points, and `hw_points_num`.

Dependencies/integration: includes `hw_shared.h`; likely used by hardware-specific LUT programming code outside the shown subset.

Risks: fixed array sizes imply ABI/programming-model assumptions; implementation is not shown here.

Study notes: this is schema-only in the provided material.
