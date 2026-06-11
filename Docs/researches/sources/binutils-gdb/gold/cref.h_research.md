# Research: sources/binutils-gdb/gold/cref.h

Source group: `group-000431-4553018970ce`
Grouped report: `Docs/researches/groups/group-000431-4553018970ce_research.md`

## `sources/binutils-gdb/gold/cref.h`
- Purpose: declares `Cref`, the public reporting collector for cross-reference and symbol-count output.
- Important symbols:
  - `Cref::add_object`, `add_archive_start`, `add_archive_stop`: lifecycle hooks called during input processing.
  - `print_symbol_counts` and `print_cref`: final report emitters.
  - `inputs_`: lazily allocated `Cref_inputs` implementation object.
- Dependencies: `<cstdio>` and forward declarations for `Object`, `Archive`, `Cref_inputs`; `Symbol_table` is referenced in method signatures.
- Integration role: lightweight interface that lets the rest of the linker record input structure without depending on the heavier implementation details in `cref.cc`.
- Risks: ownership is manual and there is no destructor here, so object lifetime is assumed to match linker lifetime.
- Study notes: this header is intentionally thin; most substantive behavior lives in `cref.cc`.
