# Research: sources/binutils-gdb/bfd/pei-i386.c

Source group: `group-000145-d5385b875897`
Grouped report: `Docs/researches/groups/group-000145-d5385b875897_research.md`

## `sources/binutils-gdb/bfd/pei-i386.c`
- Purpose: i386 PE IMAGE COFF backend wrapper for 32-bit Windows executables/objects.
- Important symbols/configuration: `TARGET_SYM i386_pei_vec`, `TARGET_NAME "pei-i386"`, `TARGET_UNDERSCORE '_'`, `COFF_SUPPORT_GNU_LINKONCE`, `COFF_LONG_FILENAMES`, `COFF_LONG_SECTION_NAMES 0`, plus i386-specific section-alignment entries.
- Dependencies: feeds configuration into `coff-i386.c`; relies on the generic PE layer for most actual PE semantics.
- Integration role: 32-bit x86 target registration with support for GNU linkonce and long filenames in object-file contexts.
- Risks: mixed policy here is subtle: executable images forbid long section names, while object handling still enables long filenames and GNU linkonce semantics.
- Study notes: compare with `pei-x86_64.c`; i386 is much thinner because unwind-table pretty-printing is not overridden here.
