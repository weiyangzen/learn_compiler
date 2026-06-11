# Research: sources/binutils-gdb/gas/testsuite/gas/cris/binop-segref.s

Source group: `group-000222-0d4e57bd08f1`
Grouped report: `Docs/researches/groups/group-000222-0d4e57bd08f1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/binop-segref.s`
CRIS regression for symbol-difference expressions across `.text` and `.data` segments, using many `add.{b,w,d}` forms against forward/backward label deltas of varying magnitude. It is particularly ABI/tooling-relevant because it tests operand-size inference and relocation/value folding for section-relative arithmetic.
