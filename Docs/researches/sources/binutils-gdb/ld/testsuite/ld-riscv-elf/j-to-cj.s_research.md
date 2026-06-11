# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/j-to-cj.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/j-to-cj.s`
Well-documented relaxation testcase: many `tail fi` calls shrink from 8B to 4B then maybe 2B, allowing a critical `tail target` to become `c.j` only on a second pass. Purpose is second-pass relaxation validation. Study comments; they define expected distances.
