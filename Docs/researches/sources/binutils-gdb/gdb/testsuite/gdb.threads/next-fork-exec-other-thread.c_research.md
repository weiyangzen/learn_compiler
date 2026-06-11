# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/next-fork-exec-other-thread.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/next-fork-exec-other-thread.c`
Purpose: `next` in one thread while another repeatedly forks and execs the same program. Important symbols: `argv0`, `MAX_LOOP_ITER`, `worker_a`, `worker_b`, `"self-call"` mode, `FORK_FUNC`. Integration role: heavy fork/exec noise in one thread should not break stepping in the other. Risk: macro-defined fork flavor and repeated `execvp` make this highly environment-sensitive.
