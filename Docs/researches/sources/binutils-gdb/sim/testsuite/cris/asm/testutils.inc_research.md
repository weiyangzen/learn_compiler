# Research: sources/binutils-gdb/sim/testsuite/cris/asm/testutils.inc

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/asm/testutils.inc`
Large CRIS assembly harness with start/exit/pass/fail, register and memory move helpers, condition-code checks, save/restore helpers, and branch expectation macros. This is the foundational macro library for CRIS asm tests; the biggest risk is hidden register/flag side effects across a very broad helper surface.
