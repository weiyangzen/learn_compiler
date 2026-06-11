# Research: sources/binutils-gdb/sim/testsuite/sh/fsub.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/fsub.s`
Purpose: basic floating subtraction coverage in single and double precision. Important cases are `0-0`, `1-0`, `1-1`, and `0-1`, with expected `-1.0` built using `fneg`. Integration role is complementary to `fadd.s` with straightforward condition-free result checks.
