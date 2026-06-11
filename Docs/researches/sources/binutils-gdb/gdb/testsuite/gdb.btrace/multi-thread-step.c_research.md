# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/multi-thread-step.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/multi-thread-step.c`
Two-thread stepping/trace fixture using a barrier so both the main thread and spawned thread execute the same `test` function in lockstep. `global = 42` is written at `bp.1` and `bp.2`, then `main` ends at `bp.3`, giving the harness clear cross-thread stepping checkpoints. Risk is scheduler/barrier dependence, though the barrier largely controls it.
