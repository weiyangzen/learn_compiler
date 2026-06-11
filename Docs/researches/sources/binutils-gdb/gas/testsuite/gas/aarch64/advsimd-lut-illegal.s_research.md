# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-lut-illegal.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-lut-illegal.s`
- Purpose: negative test for `luti2` / `luti4` lookup-table instructions.
- Important symbols/configuration: bad cases for operand mismatch, wrong types, disallowed shapes, wrong operand count, spelling, missing qualifiers, bad indexing, out-of-range operands, incorrect register stride, and structurally wrong tuple operands.
- Dependencies: parser support for LUTI syntax, vector list operands, and lane indexing.
- Integration role: stresses parser diagnostics for a structurally unusual instruction family with tuple operands.
- Risks: because the syntax is rich, failures may shift if parser precedence or tuple parsing changes.
- Study notes: especially useful for understanding the required operand form: destination vector, table tuple, indexed vector element.
