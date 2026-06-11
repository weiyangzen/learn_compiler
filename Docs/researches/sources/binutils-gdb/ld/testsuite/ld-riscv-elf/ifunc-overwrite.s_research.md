# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-overwrite.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-overwrite.s`
Defines IFUNCs `foo1/foo2/foo3`; `bar` loads GOT for `foo1`, calls `foo1` and `foo1@plt`, loads GOT for `foo2`, and data points at `foo3`. Purpose is checking multiple IFUNC relocation sites and overwrite/update behavior.
