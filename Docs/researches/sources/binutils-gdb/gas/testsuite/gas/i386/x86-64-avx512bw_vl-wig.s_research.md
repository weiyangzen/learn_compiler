# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512bw_vl-wig.s

Source group: `group-000243-288b7ba0d56b`
Grouped report: `Docs/researches/groups/group-000243-288b7ba0d56b_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512bw_vl-wig.s`
This is the AVX-512BW+VL companion test for WIG-class instructions, covering `xmm` and `ymm` forms instead of `zmm`.

- Purpose: validate assembler handling of AVX-512BW instructions that are relevant under AVX-512VL, especially operand-size-dependent encodings and compressed-displacement boundaries for 128-bit and 256-bit vectors.
- Important symbols/configuration: `.text`, `_start:`, and `.intel_syntax noprefix`. The header comment explicitly labels the set as `AVX512{BW,VL} WIG instructions`.
- Instruction families mirror a subset of the full-width file: abs, pack, add/sub, averages, compares-to-mask, multiply-add, min/max, widen/narrow moves, shuffles, variable/immediate shifts, `vpsadbw`, and unpack instructions, all in both AT&T and Intel syntaxes.
- Dependencies visible in the file: GNU assembler EVEX/VL parsing, opmask decorators, width-specific memory operand keywords (`XMMWORD PTR`, `YMMWORD PTR`, `QWORD PTR` for some widening loads), and correct disp8 scaling at XMM/YMM widths via edge offsets like `2032/2048` and `4064/4096`.
- Integration role: this extends AVX-512BW regression coverage down to VL encodings, ensuring the assembler does not only work for full-width `zmm` forms.
- Risks: like the full-width file, this is exhaustive in syntax shape but not semantic behavior; manual duplication creates maintenance burden; coverage is still selective, so unsupported or recently added BW+VL mnemonics could be absent without being noticeable here.
- Study notes: compare it against the full-width AVX-512BW file conceptually: same testing pattern, but with `xmm`/`ymm` widths, VL-specific displacement limits, and some operand-size changes for conversion instructions such as `vpmovsxbw`/`vpmovzxbw`.
