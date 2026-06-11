# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/non-stop.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/non-stop.c`
Non-stop-mode trace target with a worker thread and the main thread both running `test`, which loops ten times adding to `global`. The comments `bp.1`, `loop`, and `bp.2`/`bp.3` define control points for observing trace collection while not all threads are stopped together. Dependencies are pthreads; risk is concurrent interleaving.
