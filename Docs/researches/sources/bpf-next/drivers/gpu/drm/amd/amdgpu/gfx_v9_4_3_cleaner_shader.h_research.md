# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3_cleaner_shader.h

Source group: `group-001345-8ef4e2f15ebe`
Grouped report: `Docs/researches/groups/group-001345-8ef4e2f15ebe_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3_cleaner_shader.h`
- Purpose: compiled hex form of the cleaner shader assembly for direct inclusion in the kernel driver.
- Important symbols/config: `static const u32 gfx_9_4_3_cleaner_shader_hex[]`.
- Dependencies: consumed by `gfx_v9_4_3.c` through `adev->gfx.cleaner_shader_ptr` / `cleaner_shader_size`.
- Integration role: avoids runtime shader assembly; the driver uploads this blob as firmware-like data for `PACKET3_RUN_CLEANER_SHADER`.
- Risks: any drift from the `.asm` source becomes hard to audit because the header is opaque machine code; array contents are ABI-significant.
- Study notes: verify this header against the `.asm` when reviewing cleaner-shader changes, since the driver never interprets the blob symbolically.
