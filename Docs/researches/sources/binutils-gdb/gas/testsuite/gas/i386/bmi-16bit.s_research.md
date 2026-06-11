# Research: sources/binutils-gdb/gas/testsuite/gas/i386/bmi-16bit.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/bmi-16bit.s`
Purpose: thin harness for 16-bit BMI testing via `.code16` plus `.include "bmi.s"`. Dependency is explicit: the actual instruction corpus is in `bmi.s`, reused under a different code-generation mode. Integration role is mode-specific reuse; study note: behavior differences come from `.code16`, not from local code.
