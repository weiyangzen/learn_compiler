# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/opc-b.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/opc-b.s`
Purpose: generated IA-64 branch opcode fixture covering conditional/loop/call/indirect/predict branches and SDM 2.1/2.2 additions (`hint.b`, `vmsw.*`). Dependencies/integration: consumed by GAS tests to validate branch qualifier ordering, slot restrictions, predicate legality, branch-register forms, and long-range branch-related parsing. Risks/study notes: labels `.L0`..`.L9` plus `.space 5888` are intentional layout devices; many cases differ only by qualifiers, so review should focus on families where predication is absent or single-slot `.bbb` bundles are forced.
