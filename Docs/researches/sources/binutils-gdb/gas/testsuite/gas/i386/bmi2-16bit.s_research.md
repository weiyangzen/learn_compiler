# Research: sources/binutils-gdb/gas/testsuite/gas/i386/bmi2-16bit.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/bmi2-16bit.s`
Purpose: 16-bit-mode wrapper for BMI2 tests, using `.code16` and `.include "bmi2.s"`. Dependency is direct and visible; the harness exists to re-run the shared corpus under a different code model. Study note: any acceptance differences are intended to come from address/operand-size context, not file-local logic.
