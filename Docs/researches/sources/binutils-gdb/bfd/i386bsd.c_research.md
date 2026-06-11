# Research: sources/binutils-gdb/bfd/i386bsd.c

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/i386bsd.c`
- Purpose: BSD-flavored i386 a.out target definition.
- Important symbols/configuration: `BYTES_IN_WORD=4`, `N_HEADER_IN_TEXT=0`, `TEXT_START_ADDR=0`, `TARGET_PAGE_SIZE=SEGMENT_SIZE=4096`, `DEFAULT_ARCH=bfd_arch_i386`, `MACHTYPE_OK` accepts `M_386` or `M_UNKNOWN`.
- Dependencies: `libaout.h` and `aout-target.h`; standard BFD headers.
- Integration role: selects BSD-specific a.out layout/acceptance policy while reusing generic implementation.
- Risks: machine-type acceptance is permissive (`M_UNKNOWN`), which may broaden recognition beyond strictly tagged BSD/i386 files.
- Study notes: compared with `i386aout.c`, this file contains only declarative knobs and no custom write path.
