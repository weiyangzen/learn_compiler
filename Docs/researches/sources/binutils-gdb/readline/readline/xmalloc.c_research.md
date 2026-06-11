# Research: sources/binutils-gdb/readline/readline/xmalloc.c

Source group: `group-000592-443e5ac5351b`
Grouped report: `Docs/researches/groups/group-000592-443e5ac5351b_research.md`

## `sources/binutils-gdb/readline/readline/xmalloc.c`
- Purpose: fail-fast allocation helpers for Readline.
- Important symbols/config: `xmalloc`, `xrealloc`, and internal `memory_error_and_abort`, which prints an error and exits with status `2`.
- Dependencies/integration: central allocator for readline/tilde code; callers assume success and do not check for `NULL`.
- Risks: process-terminating OOM behavior is acceptable for a CLI library but hostile to embedders that want recovery; there are no integer-overflow guards on requested sizes before allocation.
- Study notes: the code is intentionally tiny; the main design choice is “abort instead of propagate allocation failure.”
