# Research: sources/binutils-gdb/gold/script-sections.h

Source group: `group-000443-74e6d3bdea1b`
Grouped report: `Docs/researches/groups/group-000443-74e6d3bdea1b_research.md`

## `sources/binutils-gdb/gold/script-sections.h`
- Purpose: declares `Script_sections`, the central container/executor for linker-script section layout state, plus public enums for logical section types and memory-region attributes.
- Important symbols:
  `Script_sections::Sections_elements` is a `std::list` specifically so orphan markers can be inserted mid-sequence.
  `Section_type` abstracts parser section keywords into gold semantics: `ST_NONE`, `ST_NOLOAD`, `ST_NOALLOC`.
  public methods expose the full script pipeline: start/finish `SECTIONS`, add assignments/assertions/data/fill/input specs, mark relro boundaries, map input sections, place orphans, assign addresses, manage `PHDRS`, query output-section info, and manage `MEMORY` regions.
  memory attribute bitmask constants (`MEM_EXECUTABLE`, `MEM_WRITEABLE`, `MEM_READABLE`, `MEM_ALLOCATABLE`, `MEM_INITIALIZED`) are shared with parser helpers in `script.cc`.
- Dependencies/configuration: depends on parser-side structs (`Parser_output_section_header`, `Input_section_spec`), linker core types (`Layout`, `Symbol_table`, `Output_section`, `Output_segment`, `Output_data`), and forward declarations for implementation classes defined in `script-sections.cc`.
- Integration role: this header is the contract between parsing (`script.cc`/bison helpers), generic script state (`Script_options` in `script.h`), and the layout engine. Most script-related linker operations flow through this interface.
- Risks: the API exposes many phase-sensitive mutators with implicit ordering requirements; misuse outside the expected parse/layout phases could corrupt internal state. Raw owning pointers in private vectors/lists imply non-obvious ownership.
- Study notes: use this header as the map of the script-layout subsystem. The private helpers show the two segment-building modes clearly: automatic segment synthesis vs explicit `PHDRS`-driven attachment.
