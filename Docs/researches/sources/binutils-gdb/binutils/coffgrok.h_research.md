# Research: sources/binutils-gdb/binutils/coffgrok.h

Source group: `group-000155-77fd702be1c7`
Grouped report: `Docs/researches/groups/group-000155-77fd702be1c7_research.md`

## `sources/binutils-gdb/binutils/coffgrok.h`
- Purpose: defines the intermediate representation produced by `coff_grok` and consumed by `coffdump` or other COFF-processing tools.
- Important symbols/configuration:
  - COFF base type constants `T_NULL` through `T_LNGDBL`.
  - Structural IR types: `coff_ofile`, `coff_sfile`, `coff_section`, `coff_isection`, `coff_scope`, `coff_symbol`, `coff_type`, `coff_line`, `coff_reloc`, `coff_where`, `coff_visible`.
  - `coff_type` encodes pointers/functions/arrays/aggregate defs/refs/basic/secdef in one tagged union.
  - `coff_grok(bfd *)` public API.
- Dependencies:
  - References BFD’s `struct bfd_section` and `bfd *`; otherwise mostly self-contained data definitions.
- Integration role:
  - Serves as the semantic ABI between the low-level parser and higher-level dump/conversion logic.
  - The structure layout reveals intended downstream traversal patterns: linked lists for scopes/symbols/source files and arrays for sections/line tables/relocs.
- Risks:
  - Many address/size/offset fields are `int`, which can truncate large-file or 64-bit address-space inputs.
  - Raw pointers connect nearly every node; ownership/freeing strategy is not documented here.
  - The enum/tag space is internal and unchecked at compile time across modules, so producer/consumer drift would be dangerous.
- Study notes:
  - Good file for understanding the parser’s target abstraction before reading `coffgrok.c`; especially note the distinction between symbol visibility (`coff_visible`) and storage/location (`coff_where`).
