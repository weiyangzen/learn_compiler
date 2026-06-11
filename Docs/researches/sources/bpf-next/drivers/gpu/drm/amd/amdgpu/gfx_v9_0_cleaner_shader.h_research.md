# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_0_cleaner_shader.h

Source group: `group-001344-106786513131`
Grouped report: `Docs/researches/groups/group-001344-106786513131_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_0_cleaner_shader.h`
- Purpose: embeds precompiled cleaner shader machine code as `u32` arrays.
- Important symbols:
  - `gfx_9_0_cleaner_shader_hex[]`: declared but empty, marked `__maybe_unused`.
  - `gfx_9_4_2_cleaner_shader_hex[]`: populated ISA blob for a GFX9.4.2 cleaner shader.
- Dependencies: kernel integer types and compile-time static data placement; no logic here.
- Integration role: likely intended as a firmware-like payload consumed by driver code that dispatches register/LDS/GPR scrub shaders.
- Risks:
  - The generic `gfx_9_0` array is a stub, so that path looks incomplete or intentionally disabled.
  - Hex blobs are hard to audit and can drift from any corresponding `.asm` source.
- Study note: pair this file with `gfx_v9_4_2_cleaner_shader.asm` to understand the encoded program.
