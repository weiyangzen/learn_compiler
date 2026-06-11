# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/lsdma_v7_1.c

Source group: `group-001350-e66271609b73`
Grouped report: `Docs/researches/groups/group-001350-e66271609b73_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/lsdma_v7_1.c`
- Purpose: LSDMA `7.1` PIO backend; similar role to `v6_0/v7_0` but with a changed command format.
- Important symbols: `lsdma_v7_1_funcs`, `lsdma_v7_1_copy_mem()`, `lsdma_v7_1_fill_mem()`, `lsdma_v7_1_wait_pio_status()`.
- Dependencies: `amdgpu_lsdma_wait_for()`, SOC15 register macros, `lsdma_7_1_0` register headers.
- Integration role: fills the `amdgpu_lsdma_funcs` table for `7.1`, using `COUNT` and `RAW_WAIT` fields instead of the older `BYTE_COUNT`/location/inc field set.
- Risks: still no visible chunking or bounds checks on `size`. Unlike `v6_0/v7_0`, there is no `update_memory_power_gating` hook, so callers must tolerate a smaller function table.
- Study notes: the shortened command programming suggests a hardware interface change rather than a behavioral rewrite.
