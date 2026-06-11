# Research: sources/binutils-gdb/readline/readline/history.c

Source group: `group-000590-9129f75dda70`
Grouped report: `Docs/researches/groups/group-000590-9129f75dda70_research.md`

## `sources/binutils-gdb/readline/readline/history.c`
Purpose: owns the in-memory history list, navigation cursor, entry allocation/copy/free, stifling, replacement, and mutation primitives. Important symbols/configuration: static `the_history`, `history_stifled`, `history_size`, and exported globals `history_length`, `history_offset`, `history_base`, `history_max_entries`, `max_input_history`; public entry points include `add_history`, `remove_history`, `replace_history_entry`, `clear_history`, and state snapshot helpers.

Dependencies/integration: this is the backing store used by `histsearch.c`, `histexpand.c`, `histfile.c`, and readline-side history navigation in `misc.c`; it uses allocator wrappers and the timestamp convention consumed by `histfile.c`. Risks/study notes: API callers can directly receive and mutate the raw `HIST_ENTRY **` array via `history_list()`, `history_set_history_state()` blindly trusts external pointers, `history_total_bytes()` assumes non-null timestamps, and `stifle_history()` resets `history_base` to the count removed rather than clearly incrementing from the previous base, which is worth checking against expected logical numbering.
