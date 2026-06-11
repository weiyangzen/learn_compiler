# Research: sources/binutils-gdb/gdb/completer.h

Source group: `group-000291-debb4a167d91`
Grouped report: `Docs/researches/groups/group-000291-debb4a167d91_research.md`

## `sources/binutils-gdb/gdb/completer.h`
Purpose: Public interface and core data structures for GDB completion.

Important symbols/configuration:
- `match_list_displayer`: abstraction layer for rendering completion lists in CLI/TUI.
- `completion_match`, `completion_match_for_lcd`, `completion_match_result`: helper objects for symbol-matching code to return display matches and LCD-specific matches.
- `completion_result`: owns the readline-style `char **` result plus formatting behavior for the `complete` command.
- `completion_tracker`: mutable builder for deduping matches, tracking LCD, quote handling, custom word points, and display formatting.
- Exported helpers: `make_completion_match_str`, `complete`, `complete_line`, `advance_to_*_complete_word_point`, `skip_over_slash_fmt`.
- Exported completers: filename, expression, location, symbol, command, signal, register/reggroup.

Dependencies and integration:
- Depends on `gdb-hashtab.h` and `command.h`.
- Exposes interfaces intended to be used by other GDB subsystems such as linespec and symbol completion.

Integration role:
- Defines the contract between command-specific completers and the shared completion engine.
- Encodes ownership rules: completion strings are malloc-managed because readline frees them.

Risks:
- `completion_match_for_lcd` stores raw pointers into transient storage; callers must respect the “valid for one match sequence” lifetime.
- `completion_tracker::add_completion` can throw once `max_completions` is reached.
- Custom word point completers must obey the two-phase protocol or readline integration breaks.

Study notes:
- The most important abstraction is that “completion text shown to the user” and “string used to compute common prefix” are intentionally separable.
- `completion_result::match_format_func_t` exists specifically so `complete` command output can differ from raw readline insertion behavior.
