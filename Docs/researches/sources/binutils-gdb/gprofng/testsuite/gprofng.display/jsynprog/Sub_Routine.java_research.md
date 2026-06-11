# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/Sub_Routine.java

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/Sub_Routine.java`
- Purpose: derived workload class that overrides `add_int` and adds sleep-based behavior.
- Important symbols/config: overridden `add_int`, helper `addcall`, `naptime`.
- Dependencies: extends `Routine`, references `jsynprog.Timer()` and `testtime`.
- Integration role: tests inheritance/override attribution and call stacks that bounce through subclass code.
- Risks: `naptime` prints during sleep loops, which can perturb timing; the declared native `cTimer()` is unused here.
- Study notes: `add_int` reduces work dramatically for `scale == 1`, making “slow” mode less pathological.
