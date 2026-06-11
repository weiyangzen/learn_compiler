# Research: sources/binutils-gdb/sim/testsuite/common/bits-tst.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/common/bits-tst.c`
Shared runtime appended to generated bit-test source: `calc` dispatches many simulator bit-manipulation macros by string name, and helpers `check_sext`, `check_rot`, `check_extract`, and `check_bits` compare computed behavior with generated tuples. It is deeply tied to the code emitted by `bits-gen.c`; risks are string-dispatch sprawl and the fact that unknown macro names abort at runtime.
