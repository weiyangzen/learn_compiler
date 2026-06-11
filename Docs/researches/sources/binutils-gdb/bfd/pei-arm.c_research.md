# Research: sources/binutils-gdb/bfd/pei-arm.c

Source group: `group-000145-d5385b875897`
Grouped report: `Docs/researches/groups/group-000145-d5385b875897_research.md`

## `sources/binutils-gdb/bfd/pei-arm.c`
- Purpose: generic ARM PE IMAGE COFF backend wrapper.
- Important symbols/configuration: default target names if not overridden, `COFF_IMAGE_WITH_PE`, `COFF_WITH_PE`, `PCRELOFFSET true`, `COFF_LONG_SECTION_NAMES 0`, and ARM-specific `COFF_SECTION_ALIGNMENT_ENTRIES`.
- Dependencies: delegates implementation to `coff-arm.c`, which will include the generic PE/COFF machinery configured by these macros.
- Integration role: base wrapper used directly for normal ARM PE and indirectly by `pei-arm-wince.c`.
- Risks: section alignment rules are narrow and name-based; the file itself has no runtime logic, so correctness lives in preprocessor composition.
- Study notes: this is the canonical example of the older PE backend pattern: define macros, include a machine-specific `coff-*.c`, and inherit generic PE behavior.
