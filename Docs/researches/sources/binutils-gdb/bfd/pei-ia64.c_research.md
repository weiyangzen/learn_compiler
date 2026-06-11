# Research: sources/binutils-gdb/bfd/pei-ia64.c

Source group: `group-000145-d5385b875897`
Grouped report: `Docs/researches/groups/group-000145-d5385b875897_research.md`

## `sources/binutils-gdb/bfd/pei-ia64.c`
- Purpose: IA-64 PE IMAGE COFF backend wrapper.
- Important symbols/configuration: `TARGET_SYM ia64_pei_vec`, `TARGET_NAME "pei-ia64"`, `COFF_WITH_pep` to select PE32+, `TARGET_UNDERSCORE '_'`, `COFF_LONG_SECTION_NAMES 0`.
- Dependencies: implementation comes from `coff-ia64.c`.
- Integration role: target specialization for IA-64 PE output; the file comment says support is only for `objcopy` output, which is an important capability limit.
- Risks: the “objcopy only” comment suggests incomplete linker/loader feature coverage despite registering a backend.
- Study notes: this is one of the simplest PE+ wrappers; the key detail is the `COFF_WITH_pep` switch that changes optional-header sizing/layout.
