# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/Makefile

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/Makefile`
- Purpose: build recipe for the `spufs` module and the SPU-side save/restore helper binaries.
- Important symbols: `spufs-y` object list; `spufs-$(CONFIG_COREDUMP)`; custom SPU toolchain vars `SPU_CC`, `SPU_AS`, `SPU_LD`, `SPU_OBJCOPY`; generated headers `spu_save_dump.h` and `spu_restore_dump.h`.
- Dependencies/config: requires an SPU cross-toolchain (`spu-gcc`, `spu-ld`, etc.) to compile `spu_save.c`/`spu_restore.c` and their crt0 files into raw binaries, then hexdumps them into C headers used by switch code.
- Integration role: bridges host-kernel code and embedded SPU microcode for context switching.
- Risks: unusual build dependency chain; failure is likely at build time if the SPU toolchain is absent. Binary generation is ABI-sensitive and not self-describing.
- Study notes: this file explains why `spu_save.c`/`spu_restore.c` are not ordinary kernel code even though they live in the same tree.
