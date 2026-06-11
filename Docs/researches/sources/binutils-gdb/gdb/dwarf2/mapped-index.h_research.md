# Research: sources/binutils-gdb/gdb/dwarf2/mapped-index.h

Source group: `group-000299-2710c2f58ca8`
Grouped report: `Docs/researches/groups/group-000299-2710c2f58ca8_research.md`

## `sources/binutils-gdb/gdb/dwarf2/mapped-index.h`
- Purpose: abstract base for “mapped index” readers used by GDB quick-symbol infrastructure.
- Important symbols/configuration: `dwarf_scanner_base` virtual interface: `start_reading`, `make_quick_functions`, `version_check`, `index_for_writing`, `wait_completely`, `lookup`.
- Dependencies: depends on `quick-symbol.h`; forward-declares `cooked_index` and `dwarf2_per_cu`.
- Integration role: normalizes access to different index backends (`.gdb_index`, `.debug_names`, cooked index), so per-BFD code can own one scanner polymorphically.
- Risks: intentionally weak default implementations mean subclasses must override correctly or features silently degrade; `index_for_writing` is a behavioral contract, not enforced by type system.
- Study notes: this file is architectural glue. Read it before `read-debug-names.c` and `read-gdb-index.c` to understand why both instantiate different index subclasses.
