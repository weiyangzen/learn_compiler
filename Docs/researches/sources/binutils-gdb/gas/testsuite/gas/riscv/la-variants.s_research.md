# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/la-variants.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/la-variants.s`
Purpose: compares `la`, `lla`, and `lga` behavior under `.option nopic` and `.option pic`. It uses external symbol `a` to force non-local treatment and explicitly documents intended semantics in the comment. Integration role is address-macro lowering policy; risk is PIC mode changing `la` incorrectly or `lla/lga` not staying fixed.
