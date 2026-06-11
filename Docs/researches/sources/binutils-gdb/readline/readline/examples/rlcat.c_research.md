# Research: sources/binutils-gdb/readline/readline/examples/rlcat.c

Source group: `group-000588-8b0628fb2990`
Grouped report: `Docs/researches/groups/group-000588-8b0628fb2990_research.md`

## `sources/binutils-gdb/readline/readline/examples/rlcat.c`
Purpose: hybrid `cat` clone that uses `readline()` for interactive tty input and falls back to stdio file copying otherwise.

Important symbols/configuration:
- Options:
  - `-v` show non-printing chars via `rl_untranslate_keyseq`
  - `-V` switch Readline editing mode to `vi`
  - `-E` switch back to `emacs`
  - `-N` force non-Readline path
- Interactive path binds `editing-mode` with `rl_variable_bind`.
- Non-interactive path uses `stdcat`/`fcopy`.

Dependencies:
- Readline/history plus stdio/file APIs.
- `posixstat.h`, `ctype`, locale support.

Integration role:
- Demonstrates conditional use of Readline only when stdin is a tty and no file arguments are present.

Risks:
- `while (temp = readline(""))` is old-style assignment-in-condition code; valid but easy to misread.
- Interactive loop adds history but never frees `temp`.
- `-v` rendering only special-cases non-printing ASCII, not general multibyte/non-ASCII display.

Study notes:
- The split between `readline` mode and plain `cat` mode is the main design point.
- `rl_variable_bind("editing-mode", ...)` is a compact example of runtime Readline variable configuration.
