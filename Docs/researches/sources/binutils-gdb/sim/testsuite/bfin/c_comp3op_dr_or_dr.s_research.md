# Research: sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_dr_or_dr.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_dr_or_dr.s`
Purpose: covers 3-operand DREG bitwise `|` with the same dense matrix style as the `&` test. Symbols/config: repeated register reinitialization, then `Rk = Rx | Ry` or chained compositions, with exact expected bit patterns. Dependencies/integration: one member of the core boolean-op regression set. Risks/study notes: paired reading with the `and`/`xor` files helps distinguish pure opcode issues from source/destination routing bugs.
