# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512bw_vl.s

Source group: `group-000244-4801be109d58`
Grouped report: `Docs/researches/groups/group-000244-4801be109d58_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512bw_vl.s`
This is a large positive-assembly coverage file for GNU `gas` on x86-64, targeting AVX-512BW plus AVX-512VL forms. It exercises a broad slice of byte/word vector ops across `xmm` and `ymm` widths, then repeats coverage in Intel syntax after an `.intel_syntax noprefix` switch.

Important visible symbols/configuration are minimal but deliberate: `.text`, `_start`, mask registers such as `%k7` and `%k5`, zero-masking `{z}`, broadcast decorators like `{1to4}` and `{1to8}`, and many Disp8 boundary cases such as `2032/2048`, `4064/4096`, `1016/1024`, and signed negatives. The file also mixes register, memory, scalar-register broadcast, immediate, compare-to-mask, mask-to-vector, vector-to-mask, and narrowing store forms, covering both EVEX parsing and operand-class validation. Immediate-bearing ops use both `0xab` and `123`, and memory operands deliberately vary width keywords in Intel syntax.

Dependency-wise, this source depends on the assembler understanding AVX-512BW/VL feature-gated mnemonics, EVEX masking and broadcast syntax, x86-64 addressing forms, and both AT&T and Intel parsers. Its integration role is clearly testsuite coverage rather than runnable logic: `_start` is just an anchor for a sequence of encodable instructions.

Main risks are maintenance and blind spots. The file is exhaustive-looking but hand-enumerated, so omissions or asymmetric coverage are easy to miss. The AT&T and Intel halves are not strict textual mirrors in every literal displacement, so it is better read as syntax coverage than one-to-one equivalence. Study notes: group the instructions by behavior when reading it, because the file interleaves arithmetic, packing, permutes, compares returning masks, mask moves, and memory stores; the Disp8 values are especially important because they test EVEX compressed-displacement boundaries, not arithmetic semantics.
