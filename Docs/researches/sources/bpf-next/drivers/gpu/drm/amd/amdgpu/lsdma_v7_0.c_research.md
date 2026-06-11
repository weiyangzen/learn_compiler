# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/lsdma_v7_0.c

Source group: `group-001350-e66271609b73`
Grouped report: `Docs/researches/groups/group-001350-e66271609b73_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/lsdma_v7_0.c`
- Purpose: LSDMA `7.0` implementation; essentially the `6.0` logic with the `7.0.0` generated register namespace.
- Important symbols: `lsdma_v7_0_funcs`, `lsdma_v7_0_copy_mem()`, `lsdma_v7_0_fill_mem()`, `lsdma_v7_0_update_memory_power_gating()`.
- Dependencies: same patterns as `v6_0`, but with `lsdma_7_0_0_offset.h`/`_sh_mask.h`.
- Integration role: version-specific backend for copy/fill/power-gating operations.
- Risks: same size-field and lack-of-validation concerns as `v6_0`; behavior appears intentionally duplicated.
- Study notes: good diff target against `v6_0` to confirm whether only register maps changed.
