# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/df_v1_7.h

Source group: `group-001337-24f816f90142`
Grouped report: `Docs/researches/groups/group-001337-24f816f90142_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/df_v1_7.h`
Purpose: header for DF v1.7 constants and function-table export.

Important symbols/configuration:
- `enum DF_V1_7_MGCG` defines MGCG register field values/delays.
- Exports `df_v1_7_funcs`.

Dependencies:
- Includes `soc15_common.h` for SOC15 infrastructure and type visibility.

Integration role:
- Lets probe/setup code bind the `amdgpu_df_funcs` implementation and use named MGCG constants.

Risks:
- Only a thin declaration layer; any mismatch would be compile-time visible.

Study notes:
- The enum values correspond directly to the bitfield values programmed in `df_v1_7.c`.
