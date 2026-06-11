# Research: sources/binutils-gdb/ld/ldelf.h

Source group: `group-000495-acfe2d456b92`
Grouped report: `Docs/researches/groups/group-000495-acfe2d456b92_research.md`

## `sources/binutils-gdb/ld/ldelf.h`
- Purpose: exported interface for the ELF emulation helper layer.
- Important symbols: option-state globals for note emission; lifecycle hooks `ldelf_after_parse`, `ldelf_after_open`, `ldelf_before_allocation`, `ldelf_before_plugin_all_symbols_read`; helpers for build-id/package metadata, separated-string accumulation, dynamic archive opening, orphan placement, and output-arch setup.
- Dependencies: types tie directly into linker core structures such as `lang_input_statement_type`, `search_dirs_type`, `lang_output_section_statement_type`, and `bfd`.
- Integration role: header is the contract consumed by emulation-generated code and generic linker orchestration.
- Risks: interface surface is broad and phase-sensitive; calling the wrong hook at the wrong time would affect ELF section sizing and DT_NEEDED handling.
- Study notes: signatures expose that ELF hooks require environment context (`use_libpath`, `native`, `is_linux`, `elfsize`, `prefix`) rather than deriving everything internally.
