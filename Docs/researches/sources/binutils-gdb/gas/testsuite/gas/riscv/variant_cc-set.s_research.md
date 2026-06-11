# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/variant_cc-set.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/variant_cc-set.s`
Purpose: tests `.variant_cc` interaction with symbols and `.set` aliases. It marks `foo` and `alias_foo`, then creates aliasing between `alias_bar`, `foo`, and `bar`, followed by calls through each name. Integration role is symbol-attribute propagation in ELF metadata; risk is alias chains losing variant calling-convention flags.
