# Research: sources/binutils-gdb/libbacktrace/testlib.c

Source group: `group-000511-65c1c80f9515`
Grouped report: `Docs/researches/groups/group-000511-65c1c80f9515_research.md`

## `sources/binutils-gdb/libbacktrace/testlib.c`
- Purpose: shared test helpers and global test state for libbacktrace test programs.
- Important symbols: globals `state` and `failures`, `base`, `check`, callbacks `callback_one/two/three`, error callbacks, `error_callback_create`.
- Key behavior: duplicates callback outputs with `strdup`, records failures centrally, compares expected file/line/function tuples, and aborts the process on state-creation failure.
- Dependencies: `filenames.h` for `IS_DIR_SEPARATOR`, public callback signatures from `backtrace.h`.
- Integration role: common harness layer used by `mtest`, `ttest`, compression tests, and others.
- Risks: duplicated strings are not freed in visible tests; intended for short-lived test binaries only.
- Study notes: `check` encodes expected semantics for `backtrace_full` results.
