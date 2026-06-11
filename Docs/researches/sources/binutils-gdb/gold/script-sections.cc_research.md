# Research: sources/binutils-gdb/gold/script-sections.cc

Source group: `group-000443-74e6d3bdea1b`
Grouped report: `Docs/researches/groups/group-000443-74e6d3bdea1b_research.md`

## `sources/binutils-gdb/gold/script-sections.cc`
- Purpose: implements most of gold’s linker-script `SECTIONS`/`MEMORY`/`PHDRS` execution model: output-section creation, input-section matching/sorting, dot-address evaluation, orphan placement, memory-region assignment, and segment construction.
- Important symbols:
  `Memory_region` tracks region origin/length, compatibility flags, a single shared current offset for VMA/LMA placement, and explicit section-to-region bindings.
  `Orphan_section_placement` reproduces GNU ld-like placement heuristics for unmapped sections using named anchor points like `.text`, `.rodata`, `.data`, `.bss`, relocation, TLS, and nonalloc/debug areas.
  `Sections_element` / `Output_section_element` are polymorphic script AST executors; concrete subclasses cover symbol assignments, dot assignments, assertions, fill directives, raw data emitters, and input section specs.
  `Output_section_definition` is the main per-output-section state machine: it stores script header/trailer attributes, contained elements, evaluated VMA/LMA/alignment, relro state, and the backing `Output_section*`.
  `Orphan_output_section` is a synthetic `Sections_element` wrapper inserted into the script element list so orphaned `Output_section`s participate in normal address/segment layout.
  `Phdrs_element` models one `PHDRS` entry and later materializes an `Output_segment`.
- Dependencies/configuration: heavily coupled to `Expression` evaluation, `Layout`, `Output_section`, `Output_segment`, `Symbol_table`, `parameters->options()`, ELF constants from `elfcpp`, and parser structs from `script-c.h`. Endianness, target word size, page size, `-Ttext/-Tdata/-Tbss`, `--section-start`, relocatable mode, `--section-ordering-file`, orphan handling, and NOLOAD/RELRO all affect behavior here.
- Integration role: this file is the execution backend behind parser callbacks in `script.cc`. `Script_sections` accumulates parsed script elements, then `create_sections`, `finalize_symbols`, `set_section_addresses`, and `create_segments` drive actual linker layout and segment emission.
- Risks:
  memory ownership is raw-pointer based throughout (`new` without visible destruction here), so lifecycle depends on broader gold object ownership.
  `Memory_region` keeps one offset for both VMA and LMA explicitly for GNU ld compatibility; that can be surprising when reasoning about split load/run placement.
  section matching uses `fnmatch` and compressed-debug-name normalization; pattern precedence and mixed sorted/unsorted wildcard bins intentionally mimic GNU ld only partially in edge cases.
  `Sort_output_sections::operator()` has a suspicious NOLOAD tie-break (`return true` in both asymmetric branches), which is not a strict weak ordering and may be a latent sorting bug.
  several features are acknowledged but unsupported or partially implemented (`SPECIAL`, some script section types, arbitrary-length fill values, some GNU ld corner cases).
- Study notes: follow the lifecycle in this order for understanding: parser builds `Script_sections` -> `Output_section_definition::create_sections` -> `finalize_symbols` computes symbol/dot values -> `set_section_addresses` resolves VMA/LMA/fill/input-section attachment -> `create_segments` or `create_segments_from_phdrs_clause` builds ELF segments. The `Output_section_element_input::set_section_addresses` path is the core of wildcard matching, sorting, padding, and section attachment.
