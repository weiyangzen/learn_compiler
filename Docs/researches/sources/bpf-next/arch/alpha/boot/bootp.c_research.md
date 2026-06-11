# Research: sources/bpf-next/arch/alpha/boot/bootp.c

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/boot/bootp.c`
- Purpose: BOOTP loader for an uncompressed Alpha kernel image.
- Important symbols/config: `find_pa`, `pal_init`, `move_stack`, `switch_to_osf_pal`, `runkernel`, `KERNEL_ORIGIN`, `START_ADDR`, `ZERO_PGE`, `INITRD_IMAGE_SIZE`.
- Dependencies: Alpha firmware/runtime interfaces from `<asm/console.h>`, `<asm/hwrpb.h>`, `<asm/io.h>` and generated `ksize.h`; depends on assembly helpers in `head.S`.
- Integration role: validates HWRPB assumptions, switches PALcode, relocates initrd/kernel to safe physical addresses, writes boot args and initrd metadata into `ZERO_PGE`, then jumps to kernel entry.
- Risks: highly layout-sensitive magic addresses (`VPTB`, `L1`, `START_ADDR`, `4*KERNEL_SIZE`, `5*KERNEL_SIZE`); comments admit console/virtual/physical overlap quirks. After “no callbacks or printouts from here on out”, diagnostics disappear.
- Study notes: this is a firmware-stage relocation shim, not the normal kernel decompressor; compare with `main.c` and `bootpz.c` for the three boot paths.
