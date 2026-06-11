# Research: sources/binutils-gdb/gold/mapfile.h

Source group: `group-000437-d41193304330`
Grouped report: `Docs/researches/groups/group-000437-d41193304330_research.md`

## `sources/binutils-gdb/gold/mapfile.h`

Purpose: declaration of the `Mapfile` reporting interface used by the linker to generate map files.

- Important symbols/configuration:
  - `class Mapfile`: thin stateful wrapper around `FILE*`.
  - Public API: `open`, `close`, `file`, `report_include_archive_member`, `report_allocate_common`, `print_discarded_sections`, `print_output_section`, `print_input_section`, `print_output_data`.
  - Private helpers: `advance_to_column`, `print_memory_map_header`, `print_input_section_symbols<size, big_endian>`.
  - Internal state flags: `printed_archive_header_`, `printed_common_header_`, `printed_memory_map_header_`.
  - `section_name_map_length`: fixed formatting width for map output.
- Dependencies:
  - Forward declares `Symbol`, `Relobj`, `Sized_relobj_file`, `Output_section`, `Output_data`; includes only standard I/O/string headers here.
  - `print_discarded_sections` exposes dependence on `Input_objects*` in the signature.
- Integration role:
  - Acts as the interface boundary between generic linker subsystems and map-file-specific formatting logic.
  - The API shape suggests multiple producers: archive handling, common symbol allocation, layout/output generation.
- Risks:
  - Ownership is manual and not copy-safe as shown; the class holds raw `FILE*` with destructor-based cleanup.
  - `file()` exposes the raw stream, so external writers can bypass formatting/state invariants.
- Study notes:
  - This header is useful for identifying where map output hooks exist in the linker pipeline.
  - The class is intentionally narrow: no parsing/state model beyond header-print booleans and the output stream.
