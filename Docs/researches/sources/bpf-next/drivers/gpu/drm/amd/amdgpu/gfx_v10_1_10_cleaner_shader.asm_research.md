# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v10_1_10_cleaner_shader.asm

Source group: `group-001338-54e8422d92cb`
Grouped report: `Docs/researches/groups/group-001338-54e8422d92cb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v10_1_10_cleaner_shader.asm`
Purpose: human-readable source for the GFX10.1.10 cleaner shader that clears VGPRs, SGPRs, and LDS.

Important symbols/configuration:
- `shader main`, `asic(GFX10.1)`, `type(CS)`, `wave_size(32)`.
- Control-flow labels:
  - `label_0005` clears VGPRs in an unrolled loop.
  - `label_001F` clears LDS, only for the first wave.
  - `label_sgpr_loop` clears SGPRs.
- Starts with `S_BARRIER` to keep all waves resident before early exits.

Dependencies:
- Depends on AMD GPU shader assembler syntax and hardware conventions such as `first_wave`, `exec_lo/hi`, LDS writes, and trap temp registers.

Integration role:
- Documents the exact intent behind the hex blob in `gfx_v10_0_cleaner_shader.h`; comments explain occupancy assumptions and why the barrier is required.

Risks:
- Heavily relies on wave-layout and SGPR semantics (`s0`, `s1`, `m0`, `ttmp*`); portability across stepping/ASICs is low.
- Comments note only the first 64 dwords of a larger cleaner shader are present, so consumers must know the packaging convention.
- Commented-out flat-scratch clearing suggests architecture-specific caveats.

Study notes:
- The conditional `s_cmp_eq_u32 s0, 1` gates VGPR/LDS cleaning from firmware-set user data.
- SGPR clearing uses `s_movreld_b32` self-relative writes, which is central to understanding the generated hex.
