# Research: sources/binutils-gdb/gdb/tid-parse.c

Source group: `group-000394-0aa5e7ae9043`
Grouped report: `Docs/researches/groups/group-000394-0aa5e7ae9043_research.md`

## `sources/binutils-gdb/gdb/tid-parse.c`
Purpose: parser and resolver for thread IDs and thread-ID ranges used by CLI commands. Important symbols: `invalid_thread_id_error`, `parse_thread_id`, internal `parse_thread_id_1`, `is_thread_id`, `tid_range_parser` state machine, and `tid_is_in_list`; it supports `INF.THR`, bare `THR`, numeric ranges, and `*` wildcard ranges. Dependencies: CLI numeric/range helpers from `cli-utils.h`, plus inferior/thread lookup from `inferior.h` and `gdbthread.h`. Integration: backs commands like `thread`, `thread apply`, and thread-filtered display logic. Risks/study notes: negative convenience variables are explicitly rejected, zero is invalid for both inferior/thread numbers, and parsing separates syntax validation from existence checks, so callers must decide whether an unknown-but-well-formed ID is an error or just a non-match.
