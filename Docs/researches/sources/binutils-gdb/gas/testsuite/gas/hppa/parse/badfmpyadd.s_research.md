# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/badfmpyadd.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/badfmpyadd.s`
- Purpose: Regression case around floating-point fused multiply/subtract syntax.
- Important symbols/configuration: Full procedure scaffold around `foobar`; key instruction is `fmpysub,sgl %fr5L,%fr7L,%fr5L,%fr22L,%fr4L`.
- Dependencies/integration: Uses `.EXPORT`, `.PROC`, `.CALLINFO`, `addil/ldo` relocation syntax, FP loads/stores, and `.comm` symbols `x`/`y`.
- Risks/study notes: The interesting part is the unusual FP operand/completer form; surrounding procedure boilerplate exists mainly to place it in realistic code.
