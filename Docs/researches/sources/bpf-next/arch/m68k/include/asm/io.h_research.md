# Research: sources/bpf-next/arch/m68k/include/asm/io.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/io.h`
Purpose: top-level m68k I/O selection header, choosing `io_no.h` for uClinux/ColdFire and `io_mm.h` otherwise. Important symbols are the inclusion switch and the big-endian aliases `gf_ioread32`/`gf_iowrite32`. Integration role is the arch entrypoint before `asm-generic/io.h`. Risk/study note: the entire I/O model changes across MMU/ColdFire builds, so callers rely heavily on the right config path.
