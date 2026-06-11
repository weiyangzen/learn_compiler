# Research: sources/binutils-gdb/sim/testsuite/bfin/usp.S

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/usp.S`
Supervisor/user stack-pointer handoff test: initializes `SP`, `USP`, enters user mode, verifies user `SP == USP`, changes user `SP`, triggers `EXCPT 0`, then checks exception-mode `SP` reverted to original supervisor stack and `USP` captured the user stack value. This directly validates privileged stack switching and exception entry semantics, with the event vector on `EVT3` as the integration hook.
