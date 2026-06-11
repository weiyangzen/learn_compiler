# Research: sources/binutils-gdb/readline/readline/examples/hist_purgecmd.c

Source group: `group-000588-8b0628fb2990`
Grouped report: `Docs/researches/groups/group-000588-8b0628fb2990_research.md`

## `sources/binutils-gdb/readline/readline/examples/hist_purgecmd.c`
Purpose: utility that removes exact-match or regex-matching history entries from a history file.

Important symbols/configuration:
- Flags: `-f filename`, `-r` for regex mode, `-t` for timestamp writing.
- `PURGE_REGEXP` selects `regcomp`/`regexec` matching.
- `hist_purgecmd(cmd, flags)` iterates the in-memory history list and calls `remove_history`.

Dependencies:
- `libhistory` plus POSIX regex APIs from `<regex.h>`.
- `getopt`, `HISTFILE` environment variable.

Integration role:
- Shows batch editing of the history list with either literal or pattern-based removal.

Risks:
- Like `hist_erasedups.c`, removed history entries are not freed.
- Regex compilation errors are reported per command-spec, but partial earlier mutations are not rolled back.
- `history_offset--` is manually maintained and must stay aligned with library expectations.

Study notes:
- Exact-match mode uses full-line equality only; no prefix/substring mode exists in visible code.
- Good reference for mixing `libhistory` list access with external filtering logic.
