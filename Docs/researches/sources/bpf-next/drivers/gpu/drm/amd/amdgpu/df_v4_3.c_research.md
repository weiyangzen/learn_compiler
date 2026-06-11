# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/df_v4_3.c

Source group: `group-001337-24f816f90142`
Grouped report: `Docs/researches/groups/group-001337-24f816f90142_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/df_v4_3.c`
Purpose: DF v4.3 implementation of RAS poison-mode detection.

Important symbols/configuration:
- `df_v4_3_query_ras_poison_mode()` reads low/high hardware-assert mask registers and checks four specific bits (`0`, `1`, `28`, `31`).
- Exports `df_v4_3_funcs` with only `.query_ras_poison_mode`.

Dependencies:
- DF 4.3 register offset/mask headers, `RREG32_SOC15`, `REG_GET_FIELD`, `dev_warn`.

Integration role:
- Supplies one diagnostic capability to the generic DF layer for this revision.

Risks:
- Mixed-bit states are treated as inconsistent and coerced to `false`, which may hide partial-programming faults from callers.
- Only four bits are considered visible indicators.

Study notes:
- This file is almost a direct port of the poison-query logic seen in `df_v3_6.c`, with updated register names.
