# Research: sources/binutils-gdb/sim/testsuite/lm32/testutils.inc

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/lm32/testutils.inc`
- Purpose: LM32 startup and syscall helper macros for pass/fail/exit.
- Important symbols/configuration: `scall` trap ABI with function code in `r8`; `start` also emits a `_fstack` data block, suggesting simulator/program startup expects a stack object.
- Dependencies/integration: included by LM32 tests; message-address construction uses `mvhi`/`ori` with `hi()/lo()`.
- Risks: `_fstack` is always emitted by `start`, so tests implicitly depend on this layout contract.
- Study notes: stack fixture emission makes this harness slightly less trivial than the IQ2000 version.
