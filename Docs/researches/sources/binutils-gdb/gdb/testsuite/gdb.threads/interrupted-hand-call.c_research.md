# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/interrupted-hand-call.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/interrupted-hand-call.c`
Purpose: manual inferior call interrupted by a signal delivered to another thread. Important symbols: `threads[]`, `sigabrt_received`, `hand_call_with_signal`, `sigabrt_handler`, thread-count synchronization helpers. Integration role: after all threads block, GDB can call `hand_call_with_signal()` and observe signal interaction. Risk: polling on `sigabrt_received` assumes signal delivery to the chosen thread eventually completes.
