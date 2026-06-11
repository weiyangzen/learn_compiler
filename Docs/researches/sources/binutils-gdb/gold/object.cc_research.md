# Research: sources/binutils-gdb/gold/object.cc

Source group: `group-000438-f39f2536d2b0`
Grouped report: `Docs/researches/groups/group-000438-f39f2536d2b0_research.md`

## `sources/binutils-gdb/gold/object.cc`
Purpose: main implementation of gold’s ELF object ingestion pipeline: section/header reads, symbol-table reads, special-section detection, layout decisions, local symbol finalization, compressed debug handling, deferred/plugin layout, and object registration.

- Important symbols/config: `Read_symbols_data::~Read_symbols_data`, `Xindex`, `Object::read_section_data`, `Object::find_shdr`, `Sized_relobj_file<size,big_endian>::base_read_symbols`, `do_layout`, `do_layout_deferred_sections`, `do_add_symbols`, `compute_final_local_value_internal`, `build_compressed_section_map`, `Input_objects`, `make_elf_object`, `is_elf_object`. Template parameters `size` and `big_endian` are the core ABI split.
- Dependencies: heavy use of `elfcpp` readers/writers and ELF constants; linker subsystems via `Layout`, `Symbol_table`, `Output_section`, `Incremental_inputs`, `Plugin_manager`, `Cref`, DWARF/gdb-index helpers, merge/comdat machinery, and target selection via `select_target`.
- Integration role: this is the center of regular-object handling. The visible flow is `is_elf_object` -> `make_elf_object` -> `setup`/`read_symbols` -> `layout` -> `add_symbols`, with later relocation and local-symbol output support. `Input_objects` also wires objects into global linker state, duplicate-SONAME suppression, and cref/symbol-count reporting.
- Special handling visible here:
  - Extended section indexes via `SHT_SYMTAB_SHNDX` in `Xindex`.
  - `.gnu.warning.*`, split-stack notes, `.note.GNU-stack`, `.note.gnu.property`, `.eh_frame`, `.debug_*`/`.zdebug_*`, COMDAT groups, GNU linkonce sections, and GCC LTO marker sections.
  - Two-pass layout for `--gc-sections`, ICF, and plugin-deferred section placement.
  - Compressed debug sections are optionally decompressed early when later passes are likely to need them.
  - Local symbol values are finalized against output sections, including folded sections, merged sections, TLS, IFUNC, and relocatable-output cases.
- Risks:
  - This code is stateful and pass-sensitive; `do_layout` has distinct first-pass/second-pass/deferred paths and uses sentinel `Output_section*` values (`1` and `2`) to mark intermediate states.
  - Many error paths diagnose malformed ELF metadata but continue where possible, so later phases may observe partially populated state.
  - `compute_final_local_value_internal` has many special cases around discarded, folded, merged, and relaxed sections; relocation correctness depends on those distinctions.
  - Comdat/linkonce mapping for discarded sections is heuristic in some cases and explicitly size-matched.
- Study notes:
  - Read `base_read_symbols` and `do_layout` first; together they explain most of gold’s per-object lifecycle.
  - The compressed-section path and `.eh_frame`/`.gdb_index` handling show how gold avoids reading full local symbol data unless later work requires it.
  - Template instantiations at the end are the ABI surface: only configured size/endian combinations are compiled.
