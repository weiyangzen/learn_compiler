# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/pending-fork-event-detach-ns.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/pending-fork-event-detach-ns.c`
Purpose: non-stop detach regression with many fork-spamming threads and a touch-file completion signal. Important symbols: `NUM_FORKING_THREADS`, `barrier`, `should_exit`, `sigusr1_handler`, `forking_thread`, `break_here_first`, `TOUCH_FILE_PATH`. Integration role: after detach/release, workers exit and the program touches a file so the harness can confirm completion. Risk: Linux/process-heavy and depends on external signaling plus build-time path macros.
