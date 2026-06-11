# Research: sources/binutils-gdb/bfd/hosts/pc532mach.h

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/hosts/pc532mach.h`
- Purpose: Mach host shim for PC532/ns532 traditional core support.
- Important symbols/configuration: fixes broken `UPAGES` units (`16` core-clicks => `2` pages), emits `#error` if unexpected, defines `HOST_PAGE_SIZE=1`, `HOST_SEGMENT_SIZE=NBPG`, `USRTEXT`, `USRSTACK`.
- Dependencies: `<machine/vmparam.h>`, `<sys/param.h>`.
- Integration role: same normalization role as `i386mach3.h`, but implemented more robustly.
- Risks: compile stops on unrecognized `UPAGES`, which is safer but can break portability to near variants.
- Study notes: compare with `i386mach3.h` for the same workaround implemented with a real preprocessor error.
