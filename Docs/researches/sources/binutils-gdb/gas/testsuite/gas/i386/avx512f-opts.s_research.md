# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512f-opts.s

Source group: `group-000234-5614dc4f73e0`
Grouped report: `Docs/researches/groups/group-000234-5614dc4f73e0_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f-opts.s`
Purpose: verify optional mnemonic spellings for AVX512F moves, especially `.s` suffixed forms versus plain mnemonics.

Important symbols/configuration: `.text`, `_start`, `.intel_syntax noprefix`, and `{evex}` forcing on `vmovq`. The file pairs forms like `vmovapd.s` with `vmovapd`, and does the same across `vmovap*`, `vmovdqa*`, `vmovdqu*`, `vmovsd`, `vmovss`, `vmovupd`, and `vmovups`, including masked and masked-zero variants.

Dependencies: depends on GAS mnemonic aliasing/option parsing and EVEX selection logic, plus syntax parity between AT&T and Intel modes.

Integration role: regression test for alternate accepted spellings and instruction-selection options, not for deep operand diversity.

Risks: it checks acceptance/equivalence of spellings but not visible output equivalence. The narrow focus means it will not catch unrelated EVEX encoding regressions.

Study notes: the repeated paired lines are the key signal: same operands, different mnemonic spelling. `{evex}` on `vmovq` suggests explicit encoding-family selection is also under test.
