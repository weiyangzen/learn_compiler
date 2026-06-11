# Research: sources/binutils-gdb/include/elf/wasm32.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/wasm32.h`
- Purpose: Minimal WebAssembly-target ELF relocation header with only `R_WASM32_NONE` and `R_WASM32_32`.
- Important mechanics: `END_RELOC_NUMBERS (R_WASM32_max = 1)` explicitly assigns the end symbol rather than relying on macro auto-increment.
- Risks/study notes: The explicit sentinel assignment is a good example of working around `reloc-macros.h` end-value rules. The visible ABI surface is intentionally tiny, so any richer wasm relocation model is outside this header.
