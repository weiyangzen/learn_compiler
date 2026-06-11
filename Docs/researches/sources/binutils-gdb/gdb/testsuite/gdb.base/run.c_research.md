# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/run.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/run.c`
Purpose: classic recursive factorial program for run/stack/backtrace tests. `main` optionally uses `FAKEARGV`, includes `unbuffer_output.c` to force immediate output, and `factorial` has a local `local_var` specifically for scope checks. Risk/study note: recursion and comment markers are the real probes; argument handling is secondary.
