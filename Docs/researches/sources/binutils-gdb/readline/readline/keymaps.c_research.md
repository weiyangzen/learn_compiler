# Research: sources/binutils-gdb/readline/readline/keymaps.c

Source group: `group-000590-9129f75dda70`
Grouped report: `Docs/researches/groups/group-000590-9129f75dda70_research.md`

## `sources/binutils-gdb/readline/readline/keymaps.c`
Purpose: constructs, copies, and frees readline keymaps and pulls in the built-in emacs/vi maps. Important symbols/configuration: `rl_make_bare_keymap`, `rl_empty_keymap`, `rl_copy_keymap`, `rl_make_keymap`, `rl_discard_keymap`, `rl_free_keymap`, plus compile-time inclusion of `emacs_keymap.c` and optionally `vi_keymap.c`.

Dependencies/integration: used by virtually all command dispatch paths, mode switching in `misc.c`, macro/isearch dispatch, and paren matching rebinding. Risks/study notes: `rl_copy_keymap()` is shallow for macro strings and nested keymaps, so freeing both original and copy can double-free shared children; direct inclusion of generated C fragments tightly couples build composition to this translation unit.
