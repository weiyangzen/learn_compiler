# Research: sources/binutils-gdb/readline/readline/isearch.c

Source group: `group-000590-9129f75dda70`
Grouped report: `Docs/researches/groups/group-000590-9129f75dda70_research.md`

## `sources/binutils-gdb/readline/readline/isearch.c`
Purpose: implements interactive incremental forward/reverse history search, including callback-mode continuation. Important symbols/configuration: `_rl_isearch_terminators`, global `_rl_iscxt`, `last_isearch_string`, context alloc/free helpers, and the core dispatcher `_rl_isearch_dispatch()` that interprets search keys, direction changes, rubout, yank, bracketed paste, and termination.

Dependencies/integration: consumes `history_list()` and readline line/prompt/keymap state, calls `rl_read_key()` from `input.c`, uses multibyte utilities from `mbutil.c`, and shares command bindings from keymaps and editing functions. Risks/study notes: the state machine is dense and relies on saved pointers to history lines and the current buffer; duplicate-line skipping and callback cleanup are subtle, and search behavior depends on live keymap interpretation rather than a fixed command set.
