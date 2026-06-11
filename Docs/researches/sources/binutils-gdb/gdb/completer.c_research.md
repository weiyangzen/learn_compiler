# Research: sources/binutils-gdb/gdb/completer.c

Source group: `group-000291-debb4a167d91`
Grouped report: `Docs/researches/groups/group-000291-debb4a167d91_research.md`

## `sources/binutils-gdb/gdb/completer.c`
Purpose: GDB’s core command-line completion engine. It bridges GDB-specific parsing with readline, builds completion candidates, computes the lowest common denominator (common prefix), formats results, and also reimplements match-list display so CLI/TUI can share it.

Important symbols/configuration:
- `completion_tracker` stores unique candidates in a hash table, tracks custom word boundaries, quote behavior, LCD state, and whether whitespace should be auto-appended.
- `completion_result` packages the final `char **` match list in readline layout.
- Readline hook entry points: `gdb_completion_word_break_characters`, `gdb_rl_attempted_completion_function`, plus `INIT_GDB_FILE (completer)` wiring.
- Completion families: `filename_maybe_quoted_completer`, `deprecated_filename_completer`, `location_completer`, `expression_completer`, `symbol_completer`, `command_completer`, `signal_completer`, `reg_or_group_completer`.
- Two-phase flow via `complete_line_internal_reason`: `handle_brkchars` decides break chars or custom word point; `handle_completions` generates matches.
- Global knobs/state: `max_completions`, `current_completion`, readline globals such as `rl_completer_word_break_characters`, `rl_completer_quote_characters`, `rl_filename_*`.

Dependencies and integration:
- Deeply coupled to GDB internals: command decoding (`lookup_cmd_1`, `cmd_list_element`), language word breaks, expression parsing, linespec completion, symbol/source-file collection, register groups, target architecture, user registers.
- Deeply coupled to readline APIs and global mutable state.
- Uses GDB allocation/error machinery (`xmalloc`, `gdb_exception`, `throw_error`, `htab_*`).

Integration role:
- Central dispatcher for nearly all CLI completion.
- Handles filename quoting/dequoting, special location syntax, nested command completion, and display/paging of large completion lists.
- The `complete` API exposes the same machinery to non-readline callers like the `complete` command.

Risks:
- Heavy reliance on global readline state and `current_completion` makes the design non-reentrant and effectively single-completion-at-a-time.
- Quote and custom-word-point paths are subtle; behavior differs between readline-driven completion and the `complete` command.
- `max_completions` truncation is intentional but can hide valid matches.
- Filename/location parsing has many special cases; platform-conditional path behavior can regress easily.

Study notes:
- Best trace: `complete` or readline hook -> `completion_find_completion_word` / `complete_line_internal` -> specific completer -> `completion_tracker::build_completion_result`.
- Important concept: candidates can have a display name and a different LCD string, avoiding bad prefix replacement for qualified symbols.
- The bottom half of the file is mostly readline match-list display logic copied/adapted for GDB’s CLI/TUI abstraction.
