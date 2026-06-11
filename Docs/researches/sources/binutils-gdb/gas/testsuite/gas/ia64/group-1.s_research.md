# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/group-1.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/group-1.s`
Tests COMDAT/group section syntax using `.section .text,"axG",@progbits,._foo,comdat` around a tiny procedure `_foo`. Integration targets ELF section-group metadata and IA-64 procedure labeling (`.proc/.endp`), not instruction variety. Risk is mostly linker/section-flag sensitivity.
