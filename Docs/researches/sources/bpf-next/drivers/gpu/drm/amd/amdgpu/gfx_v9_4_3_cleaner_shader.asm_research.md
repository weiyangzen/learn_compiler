# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3_cleaner_shader.asm

Source group: `group-001345-8ef4e2f15ebe`
Grouped report: `Docs/researches/groups/group-001345-8ef4e2f15ebe_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3_cleaner_shader.asm`
- Purpose: hand-written MI300 compute shader used to clear architectural state, specifically VGPRs, SGPRs, and LDS, via one or two kernel-launch modes.
- Important symbols/config: `shader main`, `asic(MI300)`, `type(CS)`, `wave_size(64)`. Control flow splits on `s0` bit 0: one path clears VGPR/LDS/lower SGPRs with `S_BARRIER`; the other starts with `s_sethalt 1` and clears remaining SGPRs. Comments explain CP/SPI launch assumptions and SGPR allocation strategy.
- Dependencies: standalone ISA source, paired with the generated hex header used by `gfx_v9_4_3.c`.
- Integration role: source of the embedded cleaner shader blob referenced when MEC firmware is new enough and cleaner-shader support is enabled.
- Risks: tightly coupled to MI300 wave/resource layout and CP setup conventions; comments explicitly rely on reserved SGPR ranges and CP-programmed `SPI_RESOURCE_RESERVE_*`; second path ends with `vcc` set to `0xee`, which is notable and should be treated as deliberate unless disproven elsewhere.
- Study notes: the opening comment is useful context for why two launches are needed; the kernel is optimized by unrolling register clears rather than using general loops.
