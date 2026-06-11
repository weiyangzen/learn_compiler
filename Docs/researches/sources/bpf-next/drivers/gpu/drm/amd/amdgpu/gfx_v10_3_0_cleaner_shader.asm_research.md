# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v10_3_0_cleaner_shader.asm

Source group: `group-001338-54e8422d92cb`
Grouped report: `Docs/researches/groups/group-001338-54e8422d92cb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v10_3_0_cleaner_shader.asm`
Purpose: GFX10.3 cleaner shader source, functionally similar to the GFX10.1 version but with architecture-specific register usage.

Important symbols/configuration:
- `shader main`, `asic(GFX10)`, `type(CS)`, `wave_size(32)`.
- Clears VGPRs, LDS, then SGPRs.
- Uses `s0` for the first-wave test and explicitly clears `flat_scratch_lo/hi`, unlike the 10.1 source.

Dependencies:
- Same AMD shader assembly environment as the 10.1 source.
- Paired with `gfx_10_3_0_cleaner_shader_hex[]` in the header blob file.

Integration role:
- Supplies the readable source of the packaged cleaner shader for GFX10.3-class hardware.

Risks:
- Header comment says “To turn this shader program on for complitaion…” and references renaming entry points; that suggests this file may be maintained with manual assembly workflow assumptions.
- Divergence from the GFX10.1 source is small but semantically important; easy place for regression if updates are not mirrored carefully.

Study notes:
- Compare this file directly against the 10.1 assembly to understand which register conventions changed between sub-generations.
- The absence of the initial `s_cmp_eq_u32` path means execution flow differs slightly from 10.1.
