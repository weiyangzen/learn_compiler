# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f-rcig.s

Source group: `group-000245-726b5c83f032`
Grouped report: `Docs/researches/groups/group-000245-726b5c83f032_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f-rcig.s`
- Purpose: very large RCIG/SAE-focused AVX-512F regression corpus, validating which EVEX instructions accept `{sae}` and how GAS spells them in both syntaxes.
- Important symbols/config: `.text`, `_start`, then Intel syntax; heavy use of `%k5` mask outputs, scalar/vector FP compare aliases, immediate predicates, integer-conversion destinations in GPRs, and many `{sae}` placements.
- Coverage focus: compare families (`vcmpeq*`, `vcmp*` aliases, `vcmppd/ps/sd/ss`), `vcomi/ucomi`, conversions (`vcvt*`), exponent/mantissa ops (`vgetexp*`, `vgetmant*`), min/max, fixup, and round-scale instructions. Immediate-controlled variants are tested with both hex and decimal immediates.
- This file is mostly register-register syntax coverage, not memory/disp8 coverage; it verifies SAE attachment points and alias tables more than addressing behavior.
- Dependencies/integration: depends on GAS EVEX parser, AVX-512F alias resolution, and correct Intel-vs-AT&T operand order for mask outputs and immediates.
- Risks/study notes: because the compare aliases are manually enumerated, alias-table drift is a real maintenance risk; this file is a good reference for every SAE-capable AVX-512F mnemonic spelling visible to the assembler.
