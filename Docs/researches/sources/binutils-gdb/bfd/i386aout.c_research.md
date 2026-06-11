# Research: sources/binutils-gdb/bfd/i386aout.c

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/i386aout.c`
- Purpose: a.out backend specialization for i386, targeted here at DJGPP/GO32-style binaries.
- Important symbols/configuration: a.out layout macros (`N_TXTOFF=0x20`, `N_TXTADDR` conditional on `ZMAGIC`, `TARGET_PAGE_SIZE=4096`, `SEGMENT_SIZE=0x400000`, `DEFAULT_ARCH=bfd_arch_i386`); `i386aout_write_object_contents` forces `M_386` machine type and standard reloc entry size before `WRITE_HEADERS`; backend data says text includes header and exec header is not counted.
- Dependencies: generic a.out framework via `aout/aout64.h`, `libaout.h`, `aout-target.h`, and BFD object/header helpers.
- Integration role: mostly macro/config specialization layered atop shared a.out implementation.
- Risks: comments admit these numbers are only known-good for GO32; other 386 a.out variants may need split backends.
- Study notes: the file is small because `aout-target.h` and `libaout.h` provide almost all behavior through macro-driven reuse.
