# Research: sources/binutils-gdb/include/elf/arc-reloc.def

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/arc-reloc.def`
Purpose: declarative ARC relocation table used through repeated `ARC_RELOC_HOWTO(...)` expansion rather than standalone C definitions. Important symbols are relocation names/numbers, field sizes, patch helpers like `replace_disp21w`/`replace_limm`, overflow modes, and symbolic formulas using linker terms such as `S`, `A`, `P`, `GOT`, `_SDA_BASE_`, `TLS_REL`, `L`, `B`, `G`, `JLI`. Dependencies/integration: depends on the includer to define `ARC_RELOC_HOWTO`, formula operators like `ME`, and all patch functions; it is the single source for ARC relocation numbering and semantics shared by ARC ELF headers/backend logic. Risks/study notes: numbering is sparse and non-monotonic, semantics are split across external macros/helpers, and TLS/GOT/SDA relocations are easy to mis-handle because this file only states intent, not validation or overflow behavior implementation.
