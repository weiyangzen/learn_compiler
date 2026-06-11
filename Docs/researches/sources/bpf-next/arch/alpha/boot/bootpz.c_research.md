# Research: sources/bpf-next/arch/alpha/boot/bootpz.c

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/boot/bootpz.c`
- Purpose: BOOTP loader for a compressed Alpha kernel image, including optional initrd relocation and decompression.
- Important symbols/config: `check_range`, `find_pa`, `pal_init`, `decompress_kernel`, `SP_on_entry`, virtual and kernel address-range macros, `MALLOC_AREA_SIZE`, `K_COPY_IMAGE_*`, `REAL_INITRD_SIZE`.
- Dependencies: same firmware/PAL helpers as `bootp.c`, plus `decompress_kernel` from `misc.c` and generated `kzsize.h`.
- Integration role: detects virtual-to-physical overlap between loaded boot image and target kernel placement, chooses in-place vs temporary decompression, moves stack if necessary, copies initrd, populates `ZERO_PGE`, and jumps to the kernel.
- Risks: overlap handling is delicate and address-translation dependent; `MALLOC_AREA_SIZE` and several comments are explicitly marked FIXME. Dummy `__kmalloc` exists only to satisfy linked inflate code, which is a notable boot-stage hack.
- Study notes: this file is the most complex Alpha boot path because it must reason about compressed payload location, decompression workspace, and firmware-loaded image aliasing.
