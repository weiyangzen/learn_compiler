# Research: sources/binutils-gdb/readline/readline/vi_keymap.c

Source group: `group-000592-443e5ac5351b`
Grouped report: `Docs/researches/groups/group-000592-443e5ac5351b_research.md`

## `sources/binutils-gdb/readline/readline/vi_keymap.c`
- Purpose: static vi-mode keymap definitions for command/movement mode and insertion mode.
- Important symbols/config: `vi_movement_keymap` and `vi_insertion_keymap`, each a `KEYMAP_ENTRY_ARRAY` indexed by byte value; `KEYMAP_SIZE > 128` blocks define behavior for extended-byte inputs.
- Dependencies/integration: entries reference command functions implemented across Readline, especially `vi_mode.c` and `text.c`; `terminal.c` later binds discovered arrow sequences into these maps.
- Risks: tables are manually curated and easy to desynchronize from command semantics; many command-mode keys are intentionally null; insertion mode treats almost every printable and high-bit byte as `rl_insert`, so multibyte correctness depends on `rl_insert` rather than the map itself.
- Study notes: compare the same key across both arrays to understand mode switching; this file is declarative, not algorithmic.
