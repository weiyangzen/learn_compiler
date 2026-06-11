# Research: sources/binutils-gdb/bfd/elf32-score.h

Source group: `group-000116-f54c1c73f03d`
Grouped report: `Docs/researches/groups/group-000116-f54c1c73f03d_research.md`

## `sources/binutils-gdb/bfd/elf32-score.h`
- Purpose: declaration surface for the 32-bit SCORE ELF backend in BFD. It exposes the target hooks implemented elsewhere and binds one backend macro, `elf_backend_common_definition`, to `_bfd_score_elf_common_definition`.
- Important symbols: the declared entry points cover relocation (`s7_bfd_score_info_to_howto`, `s7_bfd_score_elf_relocate_section`, `s7_elf32_score_reloc_type_lookup`), symbol/link handling (`s7_bfd_score_elf_hide_symbol`, `s7_bfd_score_elf_add_symbol_hook`, `s7_bfd_score_elf_adjust_dynamic_symbol`, `s7_bfd_score_elf_copy_indirect_symbol`), dynamic section lifecycle (`..._early_size_sections`, `..._late_size_sections`, `..._create_dynamic_sections`, `..._finish_dynamic_symbol`, `..._finish_dynamic_sections`), section/header processing (`..._fake_sections`, `..._section_processing`, `..._write_section`, `..._new_section_hook`), GC/discard/core-note helpers, and ELF private-data hooks.
- Dependencies: relies on BFD ELF internal types from `elf/common.h` and `elf/internal.h`; almost every API takes `bfd`, `asection`, `bfd_link_info`, `Elf_Internal_*`, or ELF hash-table structures.
- Integration role: this header is the contract between the generic ELF backend framework and the SCORE-specific implementation. `ATTRIBUTE_HIDDEN` shows these are intended as internal backend symbols, not general library API.
- Risks: very tight coupling to BFD internals and callback signatures; any signature drift in generic ELF hooks would break this file silently at compile/link integration points. The header itself contains no behavior, so correctness depends entirely on matching the expected backend conventions.
- Study notes: read this first to inventory the SCORE backend phases, then map each declaration to its implementation in `elf32-score7.c` to understand link-time flow.
