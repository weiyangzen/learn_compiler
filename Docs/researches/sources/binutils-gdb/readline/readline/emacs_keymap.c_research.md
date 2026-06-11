# Research: sources/binutils-gdb/readline/readline/emacs_keymap.c

Source group: `group-000588-8b0628fb2990`
Grouped report: `Docs/researches/groups/group-000588-8b0628fb2990_research.md`

## `sources/binutils-gdb/readline/readline/emacs_keymap.c`
Purpose: static key binding tables for Readline’s Emacs editing mode.

Important symbols/configuration:
- `emacs_standard_keymap`: base bindings for control keys, printable ASCII, rubout, and optional 8-bit range.
- `emacs_meta_keymap`: bindings for Meta-prefixed commands.
- `emacs_ctlx_keymap`: secondary dispatch table for `C-x` sequences.
- Entry format is `KEYMAP_ENTRY_ARRAY` with `ISFUNC` or `ISKMAP`; nested maps point at `emacs_meta_keymap`/`emacs_ctlx_keymap`.

Dependencies:
- Only includes `readline.h`, but references many exported Readline command functions such as `rl_forward_char`, `rl_complete`, `rl_yank_pop`, `rl_do_lowercase_version`.

Integration role:
- Supplies the default dispatch tables consumed by Readline’s keymap machinery.
- Encodes the library’s baked-in Emacs UX, including fallthrough to insertion for printable characters.

Risks:
- Many entries are null function pointers; callers must treat them as unbound commands.
- `KEYMAP_SIZE > 128` changes the ABI-visible table size and 8-bit behavior at compile time.
- Comments/documentation can drift from actual bound function names because the tables are hand-written.

Study notes:
- This file is data-heavy, not algorithmic.
- The most important structure is the nesting: `C-[` enters meta bindings, `C-x` enters the ctl-x map.
