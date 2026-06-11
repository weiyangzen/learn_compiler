# Research: sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-s390x-sp-register.s

Source group: `group-000222-0d4e57bd08f1`
Grouped report: `Docs/researches/groups/group-000222-0d4e57bd08f1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-s390x-sp-register.s`
s390x test moving SP into floating register `f1` via `.cfi_register r15, f1`, then restoring it. Important because SFrame currently tracks SP specially and this stresses register remapping.
