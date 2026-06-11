# Research: sources/binutils-gdb/sim/testsuite/example-synacor/mem.s

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/example-synacor/mem.s`
Tests `RMEM` and `WMEM`: reads instruction memory, patches the first `JMP` target, rereads through a register address, then jumps back to confirm self-modifying memory works. Study note: this file is a good entry point for understanding the example architecture’s unified memory model.
