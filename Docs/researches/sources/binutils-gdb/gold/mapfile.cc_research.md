# Research: sources/binutils-gdb/gold/mapfile.cc

Source group: `group-000437-d41193304330`
Grouped report: `Docs/researches/groups/group-000437-d41193304330_research.md`

## `sources/binutils-gdb/gold/mapfile.cc`

Purpose: implementation of GNU-ld-style map file emission. It formats archive inclusion reasons, common symbol allocation, discarded sections, output sections, synthetic output data, and per-section symbol listings.

- Important symbols/configuration:
  - `Mapfile::open` / `close`: open `stdout` for `"-"` or a named file with error reporting.
  - `advance_to_column`: central alignment helper; forces newline if current text overruns target column.
  - `report_include_archive_member`: prints archive extraction reasons, distinguishing undefined symbols from object-provided symbols.
  - `report_allocate_common`: emits the “Allocating common symbols” table.
  - `print_memory_map_header`: lazy header emission.
  - `print_input_section_symbols<size, big_endian>`: template that prints defined globals from a specific input section.
  - `print_input_section`: resolves inclusion, output section/address, compressed-vs-raw size, then optionally lists symbols.
  - `print_discarded_sections`, `print_output_section`, `print_output_data`: emit the main map body.
- Dependencies:
  - Uses `Symbol`, `Relobj`, `Sized_relobj_file`, `Output_section`, `Output_data`, `Input_objects`, and global `parameters`.
  - ELF section filtering depends on `elfcpp::SHT_PROGBITS`, `SHT_NOBITS`, `SHT_GROUP`.
  - Thread-safety is handled by explicitly locking `Relobj` with a dummy `Task` token during discarded-section iteration.
- Integration role:
  - Consumed when `main.cc` sees `--Map`; other linker components call into it to append map information during or after layout.
  - It bridges low-level object/section metadata into user-visible diagnostics about layout decisions.
- Risks:
  - `close()` unconditionally calls `fclose`; if `map_file_` is `stdout`, this closes standard output for the process.
  - Formatting depends on fixed columns and `section_name_map_length`; long names wrap by design, which may reduce readability.
  - `print_input_section` casts `Relobj*` to a sized subtype based solely on global target size/endianness assumptions.
  - `addr != -1ULL` is used as a sentinel for unresolved section offsets; callers must maintain that convention.
- Study notes:
  - This file is mostly reporting logic, but it exposes important linker concepts: included vs discarded sections, output section placement, load address, and merged/synthetic data visibility.
  - The template dispatch in `print_input_section` shows how `gold` specializes behavior by final target class.
