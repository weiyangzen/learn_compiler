# Research: sources/binutils-gdb/sim/testsuite/bfin/stk2.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/stk2.s`
Extends the stack test with nested calls: `try` builds a frame with `LINK`, manually spills `R7`/`R0`, passes a stack value to `bar`, then restores state and returns to the outer save/restore check. Integration-wise this validates call-frame layout, `[SP]` argument access, and `UNLINK`/`RTS`; the main risk is that correctness depends on exact stack-slot conventions, so even small simulator frame bugs surface here.
