# Research: sources/binutils-gdb/bfd/pe-mcore.c

Source group: `group-000144-5f1c5d9f206f`
Grouped report: `Docs/researches/groups/group-000144-5f1c5d9f206f_research.md`

## `sources/binutils-gdb/bfd/pe-mcore.c`
Purpose: PECOFF backend wrapper for Motorola MCore.

Important symbols/configuration: default target names/vectors, `COFF_WITH_PE`, `PCRELOFFSET true`, `COFF_LONG_SECTION_NAMES`, `MCORE_PE`, and optional `bfd_pe_print_pdata` defaulting to `NULL`.

Dependencies: includes `coff-mcore.c`; relies on that file and shared PE support for all real backend behavior.

Integration role: supplies the preprocessor contract that tells the generic MCore COFF backend it is building a PE flavor, with optional pdata printing.

Risks: very little local logic exists; the main risk is that pdata support is optional and may be absent (`NULL`), so tools depending on pdata pretty-printing or unwind introspection may have target-specific gaps.

Study notes: `MCORE_PE` is the notable knob here; inspect `coff-mcore.c` for branches keyed off it.
