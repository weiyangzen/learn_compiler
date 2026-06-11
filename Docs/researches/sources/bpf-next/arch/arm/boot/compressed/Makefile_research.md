# Research: sources/bpf-next/arch/arm/boot/compressed/Makefile

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/Makefile`
- Purpose: builds the relocatable decompressor/zImage payload and selects compression, debug, DT, EFI, and CPU-specific helper objects.
- Important symbols/config: `HEAD`, `OBJS`, `ZTEXTADDR`/`ZBSSADDR`, `MALLOC_SIZE`, `compress-*`, `libfdt_objs`, `KBSS_SZ`, `LDFLAGS_vmlinux`, and the `check_for_bad_syms` / `check_for_multiple_zreladdr` guards.
- Dependencies/integration: consumes `../Image`, links `head.S`, `misc.c`, string helpers, optional `atags_to_fdt.c`, `fdt_check_mem_start.c`, EFI stub library, and many assembly fragments.
- Risks/study notes: PIC constraints are strict; private `.bss` symbols are rejected because they create relocations the decompressor cannot fix independently; compression backend and DT/EFI features materially change the boot binary layout.
