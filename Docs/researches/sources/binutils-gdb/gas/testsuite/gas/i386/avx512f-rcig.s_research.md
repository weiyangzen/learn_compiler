# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512f-rcig.s

Source group: `group-000234-5614dc4f73e0`
Grouped report: `Docs/researches/groups/group-000234-5614dc4f73e0_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f-rcig.s`
Purpose: focused AVX512F test for RCIG/SAE-capable forms in 32-bit mode across compare, conversion, exponent/mantissa, min/max, fixup, and rounding instructions.

Important symbols/configuration: `.text`, `_start`, and `.intel_syntax noprefix`. It stresses `{sae}` placement with immediate-bearing instructions like `vcmpp*`, `vcvtps2ph`, `vgetmant*`, `vfixupimm*`, and `vrndscale*`, plus scalar masked forms and integer-destination converts like `vcvttsd2si` and `vcvttsd2usi`.

Dependencies: depends on GAS handling of EVEX RC/SAE modifiers, immediate parsing, mask syntax on scalar forms, and Intel/AT&T operand-order differences.

Integration role: this is the AVX512F analogue of the ER RCIG tests, but over a much broader instruction set. It is likely aimed at encoder-table correctness for special rounding-control forms.

Risks: it is heavily syntax-oriented. The visible source does not verify that illegal SAE placements are rejected, nor does it cover memory operands for most instructions.

Study notes: watch how `{sae}` moves position between AT&T and Intel forms. The pairings of `0xab` and `123` are simple immediate-encoding probes, not semantic value tests.
