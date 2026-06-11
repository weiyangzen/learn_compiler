# Research: sources/binutils-gdb/ld/ldemul.c

Source group: `group-000495-acfe2d456b92`
Grouped report: `Docs/researches/groups/group-000495-acfe2d456b92_research.md`

## `sources/binutils-gdb/ld/ldemul.c`
- Purpose: dispatch layer for linker emulation backends plus default implementations for common lifecycle hooks.
- Important symbols: static `ld_emulation`; wrappers such as `ldemul_after_parse`, `ldemul_after_open`, `ldemul_place_orphan`, `ldemul_open_dynamic_archive`; mode selection via `ldemul_choose_mode`; defaults `after_parse_default`, `after_open_default`, `before_allocation_default`, `finish_default`, `set_output_arch_default`.
- Dependencies: driven by `ld_emulation_xfer_type` instances in `EMULATION_LIST`, linker globals like `link_info`, `entry_symbol`, `command_line`, and language helpers such as `ldlang_add_undef`, `strip_excluded_output_sections`, `lang_relax_sections`.
- Integration role: central indirection point letting one generic `ld` binary select target/emulation-specific behavior at runtime while preserving a stable core pipeline.
- Risks: nearly every wrapper assumes `ld_emulation` is initialized correctly by `ldemul_choose_mode`; default behaviors can materially affect linking, e.g. auto-adding undefined entry symbols or choosing endianness from first input.
- Study notes: `finish_default` frees `os->data`, which matters because `ldelfgen.c` stores ordering metadata there; CTF hooks also route through emulation so targets can override early/late emission policy.
