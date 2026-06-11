# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/bkpt-multi-exec.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/bkpt-multi-exec.c`
Exec-chain helper that rewrites its own executable path from `bkpt-multi-exec` to `crashme` and then `execl`s it. Important symbols are local `prog`, `len`, and the path surgery using `memcpy`. Depends on string/path libc calls and `PATH_MAX`. Risk/study: hard-coded suffix lengths make this filename-sensitive.
