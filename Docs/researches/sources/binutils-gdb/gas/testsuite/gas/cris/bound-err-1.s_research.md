# Research: sources/binutils-gdb/gas/testsuite/gas/cris/bound-err-1.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/bound-err-1.s`
Purpose: negative test for CRIS `bound` memory operands under `--march=v32`. `dg-options "--march=v32"` and three `dg-error "operands"` annotations define the contract: memory forms like `[r3]` must be rejected on v32. Study note: this is arch-gating, not general syntax validation.
