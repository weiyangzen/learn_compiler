# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/bitfield-bfm.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/bitfield-bfm.s`
Canonical-form counterpart to `bitfield-alias.s`, using macros that explicitly derive `immr`/`imms` for `sbfm`/`bfm`/`ubfm` from shift/extend/insert semantics. It is valuable study material because the macros document the alias-to-canonical mapping rules; risk is arithmetic-expression correctness inside macro logic.
