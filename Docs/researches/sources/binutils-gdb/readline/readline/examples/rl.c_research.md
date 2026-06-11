# Research: sources/binutils-gdb/readline/readline/examples/rl.c

Source group: `group-000588-8b0628fb2990`
Grouped report: `Docs/researches/groups/group-000588-8b0628fb2990_research.md`

## `sources/binutils-gdb/readline/readline/examples/rl.c`
Purpose: small CLI wrapper around `readline()` that supports custom prompt, input fd, default text, and fixed-length reads.

Important symbols/configuration:
- Options:
  - `-p prompt`
  - `-u unit` -> `rl_instream`
  - `-d default` -> `rl_startup_hook = set_deftext`
  - `-n nchars` -> `rl_num_chars_to_read`
- `set_deftext` inserts startup text with `rl_insert_text`.

Dependencies:
- Readline/history headers, `fstat`, `fdopen`, locale APIs, getopt.

Integration role:
- Minimal executable showing how public globals/hooks influence `readline()` behavior.

Risks:
- `fdopen` result is not checked for `NULL`.
- Memory returned by `readline()` is printed but not freed before exit.
- Numeric option parsing uses `atoi`, so malformed input is weakly validated.

Study notes:
- Good single-file reference for `rl_startup_hook` and `rl_num_chars_to_read`.
- The `-u` path shows Readline can read from a caller-supplied `FILE *`.
