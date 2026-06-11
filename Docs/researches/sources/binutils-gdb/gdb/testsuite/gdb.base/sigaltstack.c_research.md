# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/sigaltstack.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sigaltstack.c`
Purpose: nested signal-on-altstack test. `thrower` installs handlers and one-shot timers, `catcher` recursively moves through `MAIN -> OUTER -> INNER -> LEAF`, and `main` sets up `sigaltstack` with `SIGSTKSZ * NR_LEVELS` storage. Risk/study note: this specifically probes alternate-stack unwinding and nested timer signal delivery.
