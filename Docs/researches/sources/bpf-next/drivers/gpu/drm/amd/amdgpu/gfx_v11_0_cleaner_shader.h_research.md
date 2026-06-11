# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_cleaner_shader.h

Source group: `group-001339-ef7951862fcf`
Grouped report: `Docs/researches/groups/group-001339-ef7951862fcf_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_cleaner_shader.h`
- Purpose: embeds the assembled cleaner shader as a C array for driver consumption: `static const u32 gfx_11_0_3_cleaner_shader_hex[]`.
- Important symbols/configuration: the array holds raw instruction words and ends with padding/NOP-like values. There is no extra metadata here beyond array length inferred by the consumer.
- Dependencies: depends on `u32` typedef availability and on some other driver path to upload/associate this blob with the cleaner-shader mechanism. The header itself does not describe loading logic.
- Integration role: generated/binary counterpart to the `.asm` source, suitable for inclusion in kernel C code where firmware-like instruction blobs must be compiled into the driver.
- Risks/study notes: the blob is ABI-sensitive and must stay exactly in sync with the assembly source and target ISA encoding. Because it is opaque machine code, review/debugging is difficult unless cross-checked against the `.asm` file or disassembly.
