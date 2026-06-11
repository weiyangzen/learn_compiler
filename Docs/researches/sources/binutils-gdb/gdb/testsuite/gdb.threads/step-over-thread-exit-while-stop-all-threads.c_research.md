# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-thread-exit-while-stop-all-threads.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-thread-exit-while-stop-all-threads.c`
Purpose: stress stopping all threads while others are rapidly exiting via raw `my_exit`. Important symbols: `NUM_THREADS`, `stepper_over_exit_thread`, `spawner_thread`, `break_here`, `breakpoint_hitter_thread`; dependency `../lib/my-syscalls.h`. Integration role: one thread constantly creates exiting threads while another constantly hits a breakpoint. Risk: very high event rate and no steady state by design.
