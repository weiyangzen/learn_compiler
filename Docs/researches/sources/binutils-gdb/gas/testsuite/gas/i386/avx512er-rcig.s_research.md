# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512er-rcig.s

Source group: `group-000234-5614dc4f73e0`
Grouped report: `Docs/researches/groups/group-000234-5614dc4f73e0_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512er-rcig.s`
Purpose: focused test for AVX512ER instructions that accept the `{sae}` embedded-rounding/control decoration in RCIG-style forms.

Important symbols/configuration: `.text`, `_start`, and `.intel_syntax noprefix`. Only ten instruction families appear: `vexp2ps/pd`, `vrcp28ps/pd/ss/sd`, and `vrsqrt28ps/pd/ss/sd`. The scalar forms also include masking on the destination.

Dependencies: depends on GAS support for AVX512ER feature gating, `{sae}` parsing, and Intel-vs-AT&T ordering for RCIG operands.

Integration role: narrow syntax regression test ensuring `{sae}` is accepted on the ER subset in both syntaxes.

Risks: coverage is intentionally minimal. It checks accepted spellings, but not memory forms, broadcast, displacement edges, or rejection of invalid RC combinations.

Study notes: compare this with `avx512er.s`; this file isolates the RCIG decoration, while the larger file covers the full operand surface.
