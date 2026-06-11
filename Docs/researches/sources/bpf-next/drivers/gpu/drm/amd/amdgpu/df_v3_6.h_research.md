# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/df_v3_6.h

Source group: `group-001337-24f816f90142`
Grouped report: `Docs/researches/groups/group-001337-24f816f90142_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/df_v3_6.h`
Purpose: declarations for DF v3.6 constants and exports.

Important symbols/configuration:
- `enum DF_V3_6_MGCG` defines MGCG mode values.
- Exports `df_v3_6_funcs`.
- Declares `extern const struct attribute_group *df_v3_6_attr_groups[];`.

Dependencies:
- Includes `soc15_common.h`.

Integration role:
- Header for consumers of the v3.6 DF function table and MGCG constants.

Risks:
- `df_v3_6_attr_groups[]` is declared here but no definition is visible in the provided subset; this may be defined elsewhere or be stale API surface.

Study notes:
- Small header; the interesting behavior is entirely in the `.c` file.
