# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-plt-01.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-plt-01.s`
IFUNC `foo`; `bar` loads `foo` from GOT, computes its PC-relative address, then calls `foo` and `foo@plt`. Purpose is comparing direct, GOT, and PLT views of one IFUNC.
