# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/opc-f.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/opc-f.s`
Purpose: generated IA-64 FP opcode acceptance test, including SDM 2.1 `hint.f` additions. Dependencies/integration: stresses GAS parsing for FP register classes, predicate-result compares, class masks like `@nat`, conversion mode suffix ordering, and control instructions like `fsetc`, `fclrf`, `fchkf`. Risks/study notes: most value is in suffix ordering (`fma.s.s0`, `fcvt.fx.trunc.s3`) and dual-result forms (`frcpa f4, p5 = ...`); no semantic result checking is present.
