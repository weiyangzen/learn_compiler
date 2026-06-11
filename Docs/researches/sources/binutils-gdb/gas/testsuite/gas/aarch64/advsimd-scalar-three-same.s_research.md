# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-scalar-three-same.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-scalar-three-same.s`
- Purpose: positive test for scalar three-same integer/logical/comparison AdvSIMD instructions.
- Important symbols/configuration: covers signed/unsigned saturating add/sub/shift, doubling multiply-high, compares, shifts, add/sub, and test-equal families across `b/h/s/d` as applicable.
- Dependencies: scalar AdvSIMD parser and opcode/type restrictions.
- Integration role: baseline scalar register-register coverage for a large instruction family.
- Risks: dense opcode list without grouping comments; some instructions only support subsets of element sizes, making regressions easy to miss.
- Study notes: compare signed vs unsigned opcode blocks to see shared operand structure with different mnemonic families.
