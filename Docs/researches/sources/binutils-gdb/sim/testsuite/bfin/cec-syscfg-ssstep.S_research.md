# Research: sources/binutils-gdb/sim/testsuite/bfin/cec-syscfg-ssstep.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/cec-syscfg-ssstep.S`
Purpose: test hardware single-step exceptions. `SYSCFG = 1` enables stepping, user code sets bits 0..15 in `R7`, and `_evx` verifies the `SEQSTAT` exception reason is `0x10`, then rotates `R6` one bit at a time so `R6` must match `R7` on each exception before continuing with `RTX`. It integrates as a precise CEC/debug facility regression.
