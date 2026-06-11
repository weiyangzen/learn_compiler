# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f-nondef.s

Source group: `group-000245-726b5c83f032`
Grouped report: `Docs/researches/groups/group-000245-726b5c83f032_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f-nondef.s`
- Purpose: targeted objdump/GAS regression for EVEX encodings whose bit fields are intentionally non-default, using `.insn` to force forms normal mnemonics would not express or would reject.
- Important symbols/config: no `_start`; uses raw `.insn EVEX...` directives alongside mnemonic lines and comments describing the intended EVEX state, including null vs non-null RC, EVEX `{B,R'}` combinations, and illegal broadcast-bit scenarios.
- Coverage focus: `vrndscalesd`, `vpminud`, and `vpmovdb`; the mnemonic lines establish the “normal” forms, while `.insn` injects altered encodings for disassembly verification.
- Dependencies/integration: depends on GAS raw EVEX assembler support and on downstream disassembly honoring these non-default bits instead of canonicalizing them away.
- Risks/study notes: commented-out lines show negative cases but do not themselves assert rejection here; this file is about binary-tooling visibility of unusual encodings, not instruction semantics.
