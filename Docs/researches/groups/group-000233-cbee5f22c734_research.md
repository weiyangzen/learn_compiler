## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512bw_vl.s`
Purpose: positive assembler-acceptance coverage for 32-bit AVX512BW+AVX512VL encodings on i386. The file is a giant matrix of legal forms for byte/word SIMD ops, mask-register operations, broadcast/conversion forms, masked stores, and compare/test instructions.

Important symbols/configuration: `_start` is just an anchor label; the real structure is the instruction inventory. The file exercises both AT&T syntax first and `.intel_syntax noprefix` later for the same feature family. Repeated variants cover `%xmm`/`%ymm`, `{%k7}` masking, `{z}` zeroing, memory operands, scalar-broadcast forms like `{1to4}`/`{1to8}`, immediates, and disp8 boundary cases such as `2032/2048`, `4064/4096`, `1016/1024`, and negative mirrors.

Dependencies/integration role: depends on GAS i386 EVEX parsing/encoding, AVX512BW/VL feature gating, operand-size validation, broadcast rules, and syntax-mode-specific parsers. In the testsuite, this file acts as a regression corpus for legal encodings across both syntaxes and many operand classes.

Risks/study notes: the coverage is broad but highly manual and repetitive, so drift between AT&T and Intel halves is easy to introduce. The file validates acceptance breadth more than semantic behavior. When studying it, group instructions by pattern rather than mnemonic: masked unary ops, ternary arithmetic, compares producing `%k`, masked stores, lane-width-sensitive broadcasts, and disp8 compression boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512cd.s`
Purpose: positive coverage for 32-bit AVX512CD full-width `zmm` instructions. It focuses on conflict-detection, leading-zero-count, and mask-to-vector broadcast instructions.

Important symbols/configuration: label `cd:` anchors the section. The main mnemonics are `vpconflictd/q`, `vplzcntd/q`, `vpbroadcastmw2d`, and `vpbroadcastmb2q`. The file explicitly checks masked and zero-masked destination variants, memory operands, broadcast memory forms `{1to16}` and `{1to8}`, and disp8 compression edges like `8128/8192`, `508/512`, and `1016/1024`. It also mirrors everything in Intel syntax after `.intel_syntax noprefix`.

Dependencies/integration role: depends on GAS recognizing AVX512CD-only opcodes, EVEX masking semantics, full-width `zmm` operand validation, and broadcast tuple rules. It serves as a narrow feature-suite companion to broader AVX512 tests.

Risks/study notes: coverage is feature-focused but small enough that omissions in uncommon forms could hide elsewhere. The broadcast boundary values reveal tuple-size-sensitive disp8 handling, which is likely a key implementation point in the assembler backend.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512cd_vl.s`
Purpose: positive coverage for 32-bit AVX512CD with AVX512VL enabled, extending CD instructions to `xmm` and `ymm` widths.

Important symbols/configuration: label `cd:` is reused. The instruction set mirrors `avx512cd.s`, but every operation is split across VL widths: `vpconflictd/q`, `vplzcntd/q`, `vpbroadcastmw2d`, and `vpbroadcastmb2q` on `%xmm`/`%ymm`. The test matrix again spans masking, zeroing, memory operands, broadcast forms, and width-specific disp8 limits like `2032/2048` for `xmm` and `4064/4096` for `ymm`.

Dependencies/integration role: depends on GAS feature-combination logic, since these encodings are only legal when CD and VL are both active. It complements the full-width CD test by ensuring the same parser/encoder paths work for reduced vector lengths and both syntax modes.

Risks/study notes: because this is effectively a width-scaled clone of the full-width CD test, maintenance risk is duplication rather than missing concepts. Useful study angle: compare how the same mnemonic changes legal broadcast counts and disp8 boundaries as vector width shrinks.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512dq-inval.s`
Purpose: negative test input for AVX512DQ-related instructions that must be rejected in this 32-bit context, either entirely or for specific operand/addressing combinations.

Important symbols/configuration: `_start` anchors the AT&T part, followed by `.intel_syntax noprefix` and a return to `.att_syntax prefix`. The file intentionally uses problematic forms: `vpextrq`/`vpinsrq` with EVEX markers, 64-bit-address forms like `[rax]` inside an i386 test, `vcvtqq2ps`/`vcvtuqq2ps` from `%rax`-based memory, and `vfpclasspd/ps` memory forms that are invalid here.

Dependencies/integration role: depends on the testsuite harness treating assembly failure as success for this case. It exercises parser rejection paths, feature/mode checks, and operand/address-size validation rather than encoding generation.

Risks/study notes: negative tests are brittle if diagnostics or accepted aliases change, and this file only samples a subset of invalid space. The most important reading is why each form is illegal in 32-bit mode: EVEX form restrictions, unsupported memory operand classes, and use of 64-bit registers in an i386 source file.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512dq-rcig.s`
Purpose: positive coverage for AVX512DQ round-control/SAE instruction forms in 32-bit mode. It isolates the RC/SAE grammar instead of mixing it into the much larger general DQ file.

Important symbols/configuration: `_start` anchors the AT&T block. The key mnemonics are `vrangepd/ps/sd/ss`, `vreducepd/ps/sd/ss`, and truncating conversions `vcvttpd2qq/uqq` and `vcvttps2qq/uqq`. Every line emphasizes `{sae}` placement with immediates and masked scalar destinations; the Intel half verifies equivalent operand ordering.

Dependencies/integration role: depends on GAS parsing embedded rounding/SAE decorators correctly for AVX512DQ opcodes, including syntax-specific placement rules. This file likely guards code paths distinct from ordinary operand decoding.

Risks/study notes: RC/SAE syntax is easy to regress because operand order and decorator placement differ between AT&T and Intel syntax. Study this file as a grammar test first: where `{sae}` attaches, which instructions allow it, and which widths are used for scalar vs packed forms.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512dq.s`
Purpose: comprehensive positive acceptance test for 32-bit AVX512DQ instructions. It covers broadcasts, integer/floating-point conversions, extract/insert operations, floating-point classification, bitwise vector ops, range/reduce instructions, mask-register arithmetic/moves, and mask/vector transfer instructions.

Important symbols/configuration: `_start` is the top-level label. The AT&T half is followed by a very large Intel-syntax mirror. Recurrent configuration themes are `%zmm` plus some `%ymm`/`%xmm` destinations, `{%k7}` masking, `{z}` zeroing, rounding decorators like `{rn-sae}` and `{sae}`, scalar and vector broadcast forms (`{1to8}`, `{1to16}`, `qword bcst`, `dword bcst`), and numerous disp8 boundary probes (`8128/8192`, `4064/4096`, `2032/2048`, `1016/1024`, `508/512`).

Dependencies/integration role: this file is a major regression corpus for GAS i386 EVEX support, especially AVX512DQ feature gating, tuple/broadcast metadata, mask-register instruction parsing (`kandb`, `kmovb`, `kshiftlb`, `kaddb`, etc.), and syntax parity between AT&T and Intel forms.

Risks/study notes: this is extremely broad but mechanically repetitive, so parity mistakes between the two syntax sections are the main maintenance hazard. It tests legal surface area, not runtime meaning. Best study strategy is by subsystem: broadcasts/extract-insert, fp classify/range/reduce with SAE, conversion families with width-dependent broadcasts, logical vector ops with memory tuple rules, and standalone opmask instructions.
