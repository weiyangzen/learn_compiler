# Research: sources/bpf-next/arch/mips/include/asm/vdso.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/vdso.h`
- Kernel-side metadata structure for a built MIPS VDSO image and declarations for ABI-specific images.
- Important symbols: `struct mips_vdso_image`, offsets for `sigreturn` trampolines, embedded `vm_special_mapping`, and optional `vdso_image_o32/n32`.
- Study note: build system autogenerates much of the underlying image data; kernel runtime fills mapping page arrays.
