# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/non-ldr-exc-1.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/non-ldr-exc-1.c`
Purpose: exec-from-non-leader scenarios, variant 1 with a single worker thread. Important symbols: `image`, `argv1`, `thread_execler`, special `"inf"` mode to re-exec forever. Integration role: worker `execl`s the same image, letting GDB observe thread-library teardown across exec. Risk: naming/argv convention and intentionally recursive exec behavior.
