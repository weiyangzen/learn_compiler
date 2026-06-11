# Research: sources/binutils-gdb/ld/ldlang.h

Source group: `group-000496-d8107d8f61b5`
Grouped report: `Docs/researches/groups/group-000496-d8107d8f61b5_research.md`

## `sources/binutils-gdb/ld/ldlang.h`
- Purpose: central AST/state header for linker-script handling. It defines statement node types, memory-region tracking, input-file descriptors, PHDR/nocrossref/orphan helpers, and the public `lang_*` API used across parse, layout, and write phases.
- Important symbols: `lang_statement_union_type` is the core tagged union; `lang_output_section_statement_type` carries output-section placement state, region/LMA expressions, PHDR bindings, flags, and duplicate/overlay behavior; `lang_input_statement_type` models each input file/member plus plugin/archive-related flags; `lang_memory_region_type` captures `MEMORY` script regions.
- Configuration/state: many globals expose linker-wide mutable script state, including `statement_list`, `file_chain`, `input_file_chain`, `lang_os_list`, `input_flags`, `enable_linker_version`, `delete_output_file_on_failure`, `entry_symbol`, `current_dynamic_list_p`.
- Dependencies: tightly coupled to BFD types (`bfd`, `asection`, `bfd_vma`, reloc/howto types), linker expression trees (`etree_type`/`etree_union`), ELF versioning structs, and CTF hooks.
- Integration role: parser/lexer build these nodes; `lang_process`, `lang_size_sections`, orphan placement, map output, CTF late hooks, and final write all consume this shared representation.
- Risks/study notes: this header exposes a very stateful design with many globals and bitfields. Pay attention to subtle flags like `just_syms`, `whole_archive`, `claim_archive`, `dup_output`, `align_lma_with_input`, and the distinction between `file_chain` vs `input_file_chain`. Inline helpers like `lang_statement_append` assume caller passes the correct embedded `next` field address.
