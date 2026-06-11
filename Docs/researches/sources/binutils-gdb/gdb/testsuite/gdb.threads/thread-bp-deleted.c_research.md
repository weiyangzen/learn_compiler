# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/thread-bp-deleted.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/thread-bp-deleted.c`
Purpose: tests behavior when a thread-related breakpoint is deleted while threads synchronize and the inferior later spins. Important symbols: `barrier_wait`, volatile `do_spin`, `breakpt`, `spin`, `barrier`. Dependencies/role: uses `pthread_barrier_t` plus `sleep` to create a long async window after threads exit. Risks/study notes: `spin` can run for up to 300 seconds unless GDB writes `do_spin = 0`.
