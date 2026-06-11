# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f-opts.s

Source group: `group-000245-726b5c83f032`
Grouped report: `Docs/researches/groups/group-000245-726b5c83f032_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f-opts.s`
- Purpose: option/alias test for AVX-512F move-family mnemonics with and without the `.s` suffix.
- Important symbols/config: `.text`, `_start`, then Intel syntax; every `.s`-suffixed mnemonic is paired immediately with its unsuffixed equivalent for the same operands.
- Coverage focus: move instructions only: `vmovapd/aps`, `vmovd`, `vmovdqa32/64`, `vmovdqu32/64`, `vmovq`, `vmovsd`, `vmovss`, `vmovupd`, `vmovups`, including masked and zeroing EVEX forms where applicable.
- Dependencies/integration: depends on GAS accepting `.s` as a synonym or spelling variant without changing encoding, across both AT&T and Intel syntaxes.
- Risks/study notes: very narrow functional scope, but high regression value because assembler mnemonic-option handling can drift independently of EVEX encoding logic; read it as a normalization test, not an instruction coverage test.
