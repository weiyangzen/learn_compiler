# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/fitos.c

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/fitos.c`
CPU-bound numeric workload using a simple K&R-style LCG (`IA/IC/IM`, `my_irand`) to accumulate pseudo-random values and threshold counts inside a `testtime` loop, then logging via `whrvlog`. It depends only on `stopwatch.h`; integration-wise it provides deterministic user-time work with integer/float conversion behavior, and the main caveats are global RNG state (`current_random`) and minor statistical bias from float-based range scaling.
