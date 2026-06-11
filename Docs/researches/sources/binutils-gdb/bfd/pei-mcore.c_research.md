# Research: sources/binutils-gdb/bfd/pei-mcore.c

Source group: `group-000145-d5385b875897`
Grouped report: `Docs/researches/groups/group-000145-d5385b875897_research.md`

## `sources/binutils-gdb/bfd/pei-mcore.c`
- Purpose: MCore PECOFF backend wrapper.
- Important symbols/configuration: default big/little target names, `COFF_WITH_PE`, `MCORE_PE`, `COFF_LONG_SECTION_NAMES 0`, and fallback `#define bfd_pe_print_pdata NULL`.
- Dependencies: implementation is delegated to `coff-mcore.c`.
- Integration role: registers MCore PE backends and explicitly opts out of custom `.pdata` printing unless some other define overrides it.
- Risks: lack of a pdata printer means PE exception/unwind metadata, if any, will not get machine-specific decoding from this wrapper.
- Study notes: `MCORE_PE` is likely consumed deep in the included backend; this file’s direct logic is purely configurational.
