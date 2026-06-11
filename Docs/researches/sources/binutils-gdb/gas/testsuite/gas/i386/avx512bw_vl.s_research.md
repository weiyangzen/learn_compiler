# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512bw_vl.s

Source group: `group-000233-cbee5f22c734`
Grouped report: `Docs/researches/groups/group-000233-cbee5f22c734_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512bw_vl.s`
Purpose: positive assembler-acceptance coverage for 32-bit AVX512BW+AVX512VL encodings on i386. The file is a giant matrix of legal forms for byte/word SIMD ops, mask-register operations, broadcast/conversion forms, masked stores, and compare/test instructions.

Important symbols/configuration: `_start` is just an anchor label; the real structure is the instruction inventory. The file exercises both AT&T syntax first and `.intel_syntax noprefix` later for the same feature family. Repeated variants cover `%xmm`/`%ymm`, `{%k7}` masking, `{z}` zeroing, memory operands, scalar-broadcast forms like `{1to4}`/`{1to8}`, immediates, and disp8 boundary cases such as `2032/2048`, `4064/4096`, `1016/1024`, and negative mirrors.

Dependencies/integration role: depends on GAS i386 EVEX parsing/encoding, AVX512BW/VL feature gating, operand-size validation, broadcast rules, and syntax-mode-specific parsers. In the testsuite, this file acts as a regression corpus for legal encodings across both syntaxes and many operand classes.

Risks/study notes: the coverage is broad but highly manual and repetitive, so drift between AT&T and Intel halves is easy to introduce. The file validates acceptance breadth more than semantic behavior. When studying it, group instructions by pattern rather than mnemonic: masked unary ops, ternary arithmetic, compares producing `%k`, masked stores, lane-width-sensitive broadcasts, and disp8 compression boundaries.
