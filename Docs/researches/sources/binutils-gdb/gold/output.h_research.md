# Research: sources/binutils-gdb/gold/output.h

Source group: `group-000440-15220b84a3bb`
Grouped report: `Docs/researches/groups/group-000440-15220b84a3bb_research.md`

## `sources/binutils-gdb/gold/output.h`

- **Purpose:** Core output-side linker model for gold. It defines the mapped output file abstraction (`Output_file`), the generic “thing written to the output” contract (`Output_data`), concrete section/data helpers, relocation container templates, GOT/dynamic table builders, output sections/segments, and incremental-link fill/checkpoint machinery.
- **Important symbols/configuration:**
  - `Output_file` wraps mmap/anonymous backing, resize/open/close, and direct byte access via `get_output_view`.
  - `Output_data` is the base lifecycle object: address/offset/size validity, `finalize_data_size`, TLS hooks, mapfile printing, and the global `allocated_sizes_are_fixed` guard used after layout finalization.
  - Header emitters: `Output_section_headers`, `Output_segment_headers`, `Output_file_header`.
  - Section payload helpers: `Output_section_data`, `_build`, `_const`, `_const_buffer`, `_fixed_space`, `_space`, `_zero_fill`, `_strtab`.
  - Relocation model: `Output_reloc<REL/RELA,...>`, `Output_data_reloc_generic`, `Output_data_reloc_base`, `Output_data_reloc`, `Output_relocatable_relocs`.
  - ELF runtime tables: `Output_data_got`, `Output_data_dynamic`, `Output_symtab_xindex`, `Output_data_group`.
  - Layout containers: `Output_section`, nested `Input_section`, `Output_segment`, plus relaxation/index helpers (`Output_section_lookup_maps`, `Output_relaxed_input_section`, `Merge_section_properties`).
- **Dependencies:** Heavy coupling to ELF typing and linker state via `elfcpp.h`, `layout.h`, `mapfile.h`, `reloc-types.h`, and forward-declared `Target`, `Symbol`, `Relobj`, `Stringpool`, `Relocatable_relocs`, `Output_merge_base`. Many APIs assume `parameters->target()` exists indirectly via alignment/fill behavior.
- **Integration role:** This header is the structural backbone between layout, symbol/relocation processing, incremental update support, and final ELF serialization. `Layout` computes placement; `Object::Relocate` and target code consume `Output_section`/`Output_data`; mapfile/debug/incremental code depend on the state and hooks defined here.
- **Risks:** State correctness is assertion-driven. Many methods require exact sequencing (`set_address` once, `finalize_data_size` after layout, `offset()` only when valid). The relocation templates encode many modes with bitfields/union tags, so misuse can silently corrupt emitted REL/RELA sections. Incremental-link checkpoint/free-list/relaxation paths are complex and likely fragile. `Output_file` comments explicitly mark file/view operations as thread-unsafe.
- **Study notes:** Read this as contracts, not behavior: most interesting work is in corresponding `.cc` files and target hooks. The key mental model is `Output_section` containing either raw input sections or synthetic `Output_section_data`, with `Output_segment` grouping them for program headers. The nested `Input_section` union is especially important for understanding mixed real/synthetic section layout.
