# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512f-ymm.s

Source group: `group-000234-5614dc4f73e0`
Grouped report: `Docs/researches/groups/group-000234-5614dc4f73e0_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f-ymm.s`
Purpose: tiny coverage file for YMM-to-ZMM AVX512F forms that extend or convert vector widths.

Important symbols/configuration: `.text`, `.arch generic32`, `.arch .avx512f`, label `ymm:`, and four instructions: `vpmovzxbd`, `vpmovzxwd`, `vcvtps2pd`, `vcvtpd2ps`.

Dependencies: depends on GAS architecture gating and operand-width validation for mixed-width YMM/ZMM forms.

Integration role: targeted smoke test for a small subset of width-expanding AVX512F instructions that could be missed in broader ZMM-centric corpora.

Risks: extremely narrow. It does not exercise masks, memory operands, broadcast, or syntax variants.

Study notes: the file’s value is operand-shape specificity. Each instruction uses a mixed-width source/destination pair, so it is mainly guarding width-table entries.
