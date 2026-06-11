# Research: sources/binutils-gdb/libiberty/argv.c

Source group: `group-000521-5a453b336f7a`
Grouped report: `Docs/researches/groups/group-000521-5a453b336f7a_research.md`

## `sources/binutils-gdb/libiberty/argv.c`
- Purpose: argument-vector utilities plus response-file expansion.
- Important symbols:
  - `dupargv`, `freeargv`, `countargv`: copy/free/count `argv` arrays.
  - `buildargv`: parses shell-like whitespace/quote/backslash syntax into `argv`.
  - `writeargv`: emits escaped arguments, one per line.
  - `expandargv`: replaces `@file` arguments with parsed contents of response files, recursively.
  - `consume_whitespace`: internal scanner helper.
- Dependencies/configuration: uses `xmalloc`, `xrealloc`, `xstrdup`, `xexit`, `safe-ctype` character macros, `stat`, `fopen`/`fread`, `memmove`/`memcpy`.
- Integration role: shared CLI infrastructure for tools that need portable argument parsing and `@response-file` support.
- Risks:
  - `buildargv` documentation says empty input yields one empty argument, but visible logic returns an empty vector (`argv[0] = NULL`).
  - Quote/backslash rules are shell-like but not a full shell grammar.
  - `expandargv` silently skips unreadable `@file`s; only directory or recursion-limit cases hard-fail.
  - Recursion limit is fixed at `2000`.
- Study notes: `expandargv` duplicates the original `argv` lazily only when the first expansion occurs.
