# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v10_0_cleaner_shader.h

Source group: `group-001338-54e8422d92cb`
Grouped report: `Docs/researches/groups/group-001338-54e8422d92cb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v10_0_cleaner_shader.h`
Purpose: embeds precompiled cleaner-shader machine code for GFX10 variants as C arrays.

Important symbols/configuration:
- `gfx_10_1_10_cleaner_shader_hex[]`
- `gfx_10_3_0_cleaner_shader_hex[]`
- Both are `static const u32` blobs, so inclusion creates TU-local copies.

Dependencies:
- Requires `u32` definition from kernel headers.
- Semantically paired with the assembly sources shown below; the blobs are ABI-sensitive firmware-like payloads.

Integration role:
- Provides immutable instruction streams that driver code can upload/point hardware at for register/LDS cleanup.

Risks:
- Any mismatch between these hex arrays and the `.asm` sources is hard to detect by inspection.
- Because they are raw instruction words, even small edits can silently break hardware behavior.
- `static` arrays in a header duplicate storage in every including translation unit.

Study notes:
- The two variants differ in a few control words and register-reset instructions, reflecting ASIC-specific behavior.
- Treat this file as generated/binary-tooling-adjacent, not hand-maintained logic.
