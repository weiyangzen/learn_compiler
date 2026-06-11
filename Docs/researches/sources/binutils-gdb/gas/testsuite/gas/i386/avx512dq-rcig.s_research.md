# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512dq-rcig.s

Source group: `group-000233-cbee5f22c734`
Grouped report: `Docs/researches/groups/group-000233-cbee5f22c734_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512dq-rcig.s`
Purpose: positive coverage for AVX512DQ round-control/SAE instruction forms in 32-bit mode. It isolates the RC/SAE grammar instead of mixing it into the much larger general DQ file.

Important symbols/configuration: `_start` anchors the AT&T block. The key mnemonics are `vrangepd/ps/sd/ss`, `vreducepd/ps/sd/ss`, and truncating conversions `vcvttpd2qq/uqq` and `vcvttps2qq/uqq`. Every line emphasizes `{sae}` placement with immediates and masked scalar destinations; the Intel half verifies equivalent operand ordering.

Dependencies/integration role: depends on GAS parsing embedded rounding/SAE decorators correctly for AVX512DQ opcodes, including syntax-specific placement rules. This file likely guards code paths distinct from ordinary operand decoding.

Risks/study notes: RC/SAE syntax is easy to regress because operand order and decorator placement differ between AT&T and Intel syntax. Study this file as a grammar test first: where `{sae}` attaches, which instructions allow it, and which widths are used for scalar vs packed forms.
