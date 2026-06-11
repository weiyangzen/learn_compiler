# Research: sources/binutils-gdb/sim/testsuite/bpf/mov.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bpf/mov.s`
Validates `mov` vs `mov32` sign-extension behavior with immediates and register copies, including edge cases like `0x80000000` and “casting shenanigans.” This is mainly about architectural width rules, so it is especially useful when a simulator mishandles upper 32-bit preservation.
