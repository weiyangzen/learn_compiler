# Research: sources/binutils-gdb/bfd/coff-ia64.c

Source group: `group-000089-65b269c14d32`
Grouped report: `Docs/researches/groups/group-000089-65b269c14d32_research.md`

## `sources/binutils-gdb/bfd/coff-ia64.c`
- Purpose: minimal PE-only IA-64 COFF backend.
- Important symbols/configuration: `#error non-PE COFF unsupported`; `howto_table[]` only contains `EMPTY_HOWTO (0)`; `ia64coff_object_p()` customizes format probing for PE images before delegating to `coff_object_p`.
- Dependencies: depends on `coff/ia64.h`, `coff/pe.h`, generic COFF infrastructure, and `coffcode.h`.
- Integration role: primarily supplies a target vector and enough PE-format validation to identify IA-64 COFF/PE objects. Relocation handling is intentionally stubbed.
- Behavior details: `ia64coff_object_p()` validates DOS and NT signatures, then seeks to a synthetic position so that generic `coff_object_p()` can read the expected PE COFF header layout.
- Risks: relocation support is effectively absent (`in_reloc_p()` always false, empty howto table); target acceptance depends on PE-header probing hacks and will reject non-PE inputs immediately.
- Study notes: this is a skeletal backend. The main thing to understand is the format-detection shim rather than relocation or linker semantics.
