# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3_cleaner_shader.asm

Source group: `group-001339-ef7951862fcf`
Grouped report: `Docs/researches/groups/group-001339-ef7951862fcf_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3_cleaner_shader.asm`
- Purpose: hand-written GFX11 compute shader that scrubs execution state after use by zeroing VGPRs, SGPRs, and a 64KB LDS slice. Comments frame it as a Navi3 cleaner and note it is the first 64 dwords of a larger 192-dword shader.
- Important symbols/configuration: `shader main`, `asic(GFX11)`, `type(CS)`, `wave_size(32)`, plus loop labels `label_0005`, `label_001F`, `label_0023`, `label_sgpr_loop`. `S_BARRIER` is explicitly used to ensure all waves launch before any can terminate, avoiding partial SGPR cleanup.
- Dependencies/assumptions: tightly bound to AMD GFX11 ISA and compute-launch conventions. The code assumes `s0` carries a `first_wave` bit when only `COMPUTE_PGM_RSRC2.tg_size_en` is enabled, uses `m0` for indexed `movreld`, and relies on LDS/thread ID behavior from `v_mbcnt_*`.
- Integration role: this is the source form for the generated cleaner-shader binary blob in the companion header. The visible driver later exposes `PACKET3_RUN_CLEANER_SHADER`, so this shader is part of the hardware/firmware-assisted queue cleanup path.
- Risks/study notes: this file is dominated by architecture-specific magic constants (`0x58`, `0x68`, `0x3f`, `0x400`) and comment-heavy intent. Several loop counts/comments look non-obvious against the raw immediates, so any edit requires ISA-level validation, not just source review. LDS clearing is only done by the first wave in the workgroup, so correctness depends on the documented launch geometry.
