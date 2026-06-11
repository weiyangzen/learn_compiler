# Research: sources/binutils-gdb/bfd/i386msdos.c

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/i386msdos.c`
- Purpose: BFD backend for plain MS-DOS MZ executables, treated as a simple executable format rather than PE/NE/LE.
- Important symbols/configuration: `msdos_object_p` validates `IMAGE_DOS_SIGNATURE`, rejects PE/NE/LE/LX by probing `e_lfanew`, creates a single `.text` section starting at header paragraph boundary; `msdos_write_object_contents` emits a 512-byte DOS header and computes page counts/stack pointer; `msdos_set_section_contents` maps section VMA directly after the fixed header.
- Dependencies: `coff/msdos.h`, a.out helper `aout_32_mkobject`, generic BFD jump-table helpers.
- Integration role: provides minimal executable read/write support for old DOS binaries and reuses generic/no-symbol/no-reloc behaviors for most of the vector.
- Risks: assumes a single loadable `.text`-style payload and does not model relocations or symbols; several header constants are marked `XXX???`, so emitted metadata is pragmatic rather than fully explained.
- Study notes: the backend chooses `bfd_mach_i386_i8086`, reflecting 16-bit execution even though it lives under i386 naming.
