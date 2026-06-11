# Research: sources/binutils-gdb/sim/testsuite/common/fpu-tst.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/common/fpu-tst.c`
Adapter layer between Berkeley SoftFloat/TestFloat-style hooks and the simulator FPU implementation: it maps flags, rounding modes, conversions, arithmetic, comparisons, and sqrt through `sim_fpu_*` helpers while preserving simulator status bits. No local `main` is visible here, so the visible role is infrastructure rather than standalone test logic; it is binary-accuracy sensitive because it bridges two floating-point semantic models.
