# Research: sources/binutils-gdb/gdb/memory-map.c

Source group: `group-000328-2ac3932cdb7a`
Grouped report: `Docs/researches/groups/group-000328-2ac3932cdb7a_research.md`

## `sources/binutils-gdb/gdb/memory-map.c`
- Purpose: parses target-supplied XML memory maps into `std::vector<mem_region>`.
- Build configuration: when `HAVE_LIBEXPAT` is absent, `parse_memory_map` only warns once and returns an empty vector; with Expat, parsing uses GDB’s XML support layer.
- Important symbols: `memory_map_parsing_data`, element callbacks `memory_map_start_memory`, `memory_map_end_memory`, `memory_map_start_property`, `memory_map_end_property`; schema tables `property_attributes`, `memory_children`, `memory_type_enum`, `memory_attributes`, `memory_map_children`, `memory_map_elements`.
- Core logic: each `<memory start= length= type=>` becomes a `mem_region`; `type` maps `ram/rom/flash` to `mem_access_mode`; `<property name="blocksize">` is currently the only interpreted child property and is required for `MEM_FLASH`.
- Dependencies: `memory-map.h`, and under XML-enabled builds `xml-support.h` plus GDB XML parser helpers.
- Integration role: feeds `target_memory_map()` consumers such as `memattr.c`; schema is effectively part of the remote/target protocol contract.
- Risks: unknown properties are only debug-logged; parse errors return an empty vector without throwing; flash sections lacking `blocksize` hard-fail the parse.
- Study notes: the callback tables define the accepted XML grammar more clearly than the function bodies.
