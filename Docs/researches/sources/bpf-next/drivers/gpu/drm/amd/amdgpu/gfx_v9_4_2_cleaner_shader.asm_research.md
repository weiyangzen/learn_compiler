# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2_cleaner_shader.asm

Source group: `group-001344-106786513131`
Grouped report: `Docs/researches/groups/group-001344-106786513131_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2_cleaner_shader.asm`
- Purpose: human-readable AMD GPU assembly for the cleaner shader used to scrub LDS, SGPRs, and VGPRs on MI200-class hardware.
- Important symbols/configuration:
  - Declares `shader main`, `asic(MI200)`, `type(CS)`, `wave_size(64)`.
  - Comments document a two-kernel strategy:
    - one path clears VGPRs, LDS, and lower SGPRs with `S_BARRIER`;
    - another path clears remaining SGPRs using `s_sethalt 1`.
  - Control flow depends on SGPR input state and workgroup topology assumptions.
- Dependencies:
  - AMD GPU ISA assembler/tooling.
  - Driver/CP-side setup of user-data and resource-reserve registers as described in comments.
- Integration role: explains the intent behind the opaque cleaner-shader hex and the multi-dispatch scrub design in the driver.
- Risks:
  - Comments explicitly say this source is not in the final compilation form and needs symbol renaming to turn on.
  - Very hardware- and scheduler-specific; correctness depends on exact launch geometry and CP behavior.
  - Because the driver also contains raw hex arrays, source and embedded binary can drift.
- Study note: this file is the best reference for understanding why separate dispatches are needed and what the GPR/LDS scrub shaders are trying to guarantee.
