# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512_vpopcntdq_vl.s

Source group: `group-000231-f4023a1a44b9`
Grouped report: `Docs/researches/groups/group-000231-f4023a1a44b9_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_vpopcntdq_vl.s`
- Purpose: VL-sized companion tests for `AVX512VL+VPOPCNTDQ`, covering narrower vector lengths instead of ZMM-only forms.
- Important symbols/configuration: `.text`, `vpopcnt`, and Intel-syntax switch; comments explicitly call out disp8 cases.
- Visible dependencies: YMM in AT&T mode, then XMM in Intel mode; mask and zeroing decorators; broadcasts for dword/qword elements; 32-bit addressing with VL-specific disp8 edges (`4064/4096`, `2032/2048`, `508/512`, `1016/1024`).
- Integration role: ensures GAS handles VPOPCNTDQ when EVEX VL shrinks vector width, which changes valid broadcast counts and compressed displacement scaling.
- Risks: syntax blocks are not symmetric by width ordering, so reviewers need to track intended VL coverage rather than line-by-line identity; mixed YMM/XMM focus can hide missing permutations.
- Study notes: compare this file against the ZMM version to see how VL changes only operand widths, broadcast multiplicities, and disp8 thresholds.
