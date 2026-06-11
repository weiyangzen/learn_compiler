## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx_f-evex.s`
- Purpose: exhaustive positive test for 64-bit APX_F-capable instructions forced through the `{evex}` pseudo-prefix; `_start` enumerates arithmetic, logic, shifts/rotates, BMI/BMI2, KMOV, system, MOVDIR, WRSS/U, and compare-exchange-add forms across byte/word/dword/qword widths.
- Dependencies/integration: depends on GAS EVEX/APX_F parsing, register-width selection, memory addressing, and opcode promotion rules; biggest risks are table drift and false confidence because this file is all acceptance coverage, with dense repetition useful for studying operand-form coverage patterns.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-arch-1.s`
- Purpose: minimal `.arch` feature-enable test; `.arch generic64` then `.arch .sse4.1` gates a small SSE4.1 sample (`ptest`, `round*`, `phminposuw`).
- Dependencies/integration: exercises directive-driven ISA enablement rather than command-line `-march`; risk is narrow coverage because it only proves a few positive instructions after the mode switch.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-arch-2-1.s`
- Purpose: wrapper file containing only `.include "x86-64-arch-2.s"`.
- Dependencies/integration: directly depends on the shared source body in `x86-64-arch-2.s`; likely used to run the same instruction corpus under a distinct harness configuration, so main risk is include-based indirection hiding which driver settings differ.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-arch-2-2.s`
- Purpose: second wrapper around `.include "x86-64-arch-2.s"`.
- Dependencies/integration: same shared dependency and role as `-2-1`; study note is that the duplicated include wrappers imply the testsuite varies assembler flags externally rather than in-file.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-arch-2-3.s`
- Purpose: third wrapper around `.include "x86-64-arch-2.s"`.
- Dependencies/integration: same dependency/integration pattern as the other wrappers; risk is maintenance drift if harness meaning changes while the included payload stays fixed.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-arch-2.s`
- Purpose: broad `-march=` feature smoke test spanning legacy and extension families from `cmove`, `syscall`, MMX/SSE generations, AES/PCLMUL/FMA, virtualization, XSAVE, BMI/TBM, PadLock, and LAHF/SAHF.
- Dependencies/integration: relies on GAS feature tables mapping each mnemonic to a CPU/extension bit; central shared corpus for the `x86-64-arch-2-*` include wrappers, with risk that only one mnemonic per feature leaves operand-encoding edge cases uncovered.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-arch-3.s`
- Purpose: follow-on `-march=` coverage for newer features: SMAP, ADCX/ADOX, RDSEED, CLZERO, SHA, XSAVEC/XSAVES, CLFLUSHOPT, MONITORX/MWAITX variants, CLWB, MCOMMIT, RDPID, RDPRU, and WBNOINVD.
- Dependencies/integration: stresses opcode availability plus operand-width variants and optional no-operand forms; risk is mostly positive-only validation, especially for atypical instructions like `monitorx`/`mwaitx`.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-arch-4-1.s`
- Purpose: tests later `-march=` feature recognition for AVX-512 subsets (`F`, `DQ`, `IFMA`, `CD`, `BW`, `VL`, `BF16`, `VBMI`, `VBMI2`, `VNNI`, `BITALG`, `VPOPCNTDQ`), plus `gf2p8mulb` and `rmpquery`.
- Dependencies/integration: depends on feature-granular opcode gating, especially overlapping AVX-512 subset logic; risk is thin operand coverage because each extension is represented by one or two mnemonics.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-arch-4.s`
- Purpose: additional `-march=` corpus for `invlpgb`, `tlbsync`, 256-bit VPCLMUL variants, VAES, SNP instructions (`psmash`, `pvalidate`, `rmpupdate`, `rmpadjust`), `invpcid`, and PKU (`rdpkru`, `wrpkru`).
- Dependencies/integration: emphasizes newer AMD/Intel system-extension feature flags alongside vector crypto; study note is the mix of system and SIMD instructions in one feature-selection file.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-arch-5.s`
- Purpose: compact `-march=` check for AVX_VNNI, MOVDIRI/MOVDIR64B, AVX512_VP2INTERSECT, and `prefetchit0`.
- Dependencies/integration: useful as a narrow capability probe file; risk is no operand boundary coverage beyond a single representative form per feature.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-arch-6.s`
- Purpose: compact `-march=` check for AVX512BMM, AVX_NE_CONVERT, AVX_IFMA, AVX_VNNI_INT8, and AVX512-FP16.
- Dependencies/integration: validates that recent extension names map to accepted mnemonics; study note is that it intentionally mixes 128/256/512-style vector families in one smoke file.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-gather.s`
- Purpose: extensive positive test for AVX gather forms (`vgather*`, `vpgather*`) across x/y vector sizes, high registers, many SIB/displacement combinations, and both AT&T and Intel syntaxes.
- Dependencies/integration: depends on the gather-specific memory grammar using XMM/YMM index registers plus syntax-switch correctness via `.intel_syntax noprefix`; main risk is breadth without negative cases, but it is strong as an address-encoding regression corpus.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-ifma-inval.s`
- Purpose: negative test for AVX-IFMA availability by setting `.arch .noavx512ifma` and then assembling masked/high-register/ZMM `vpmadd52huq` forms.
- Dependencies/integration: depends on the assembler rejecting these mnemonics/forms under the disabled feature state; study note is that the chosen operands also probe EVEX-only traits, not just mnemonic gating.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-ifma.s`
- Purpose: positive AVX-IFMA coverage using macro `test_insn` for `vpmadd52huq`/`vpmadd52luq`, spanning default, `{evex}`, `{vex}`, memory, high registers, and then explicit `.arch .avx_ifma`.
- Dependencies/integration: macro structure keeps the two mnemonics aligned and highlights encoding-selection behavior; risk is mostly absence of invalid permutations and mask/broadcast coverage.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-ne-convert.s`
- Purpose: large coverage file for AVX-NE-CONVERT broadcast and conversion instructions, including bf16/half conversions, explicit `{evex}`/`{vex}`/`{vex3}` selectors, displacement-boundary comments, and mirrored Intel syntax.
- Dependencies/integration: stresses opcode naming variants (`x`/`y` suffixed forms), vector width rules, broadcast decorators, and both parsers; risk is maintainability because the file is highly repetitive and comments encode expected displacement behavior implicitly.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-scalar-2.s`
- Purpose: scalar move-focused AVX test for the `-mavxscalar=256 -msse2avx` mode combination, covering legacy `movd/movq` and VEX `vmovd/vmovq` register/memory/GPR transfers.
- Dependencies/integration: checks scalar instruction promotion/translation behavior rather than arithmetic semantics; study note is the deliberate inclusion of both legacy and VEX spellings for the same data-move families.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-scalar.s`
- Purpose: comprehensive scalar AVX corpus for `sd`/`ss` arithmetic, comparisons, conversions, moves, immediate-compare forms, rich addressing, and both AT&T/Intel syntaxes under `.allow_index_reg`.
- Dependencies/integration: depends on scalar AVX operand ordering, comparison mnemonic aliases, size inference, and syntax frontend parity; risk is sheer volume, but it serves as a core regression source for scalar encoding rules.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-swap-2.s`
- Purpose: large source-swapping test for AVX/AVX2 three-operand arithmetic, logic, integer SIMD, and compare instructions on XMM/YMM registers.
- Dependencies/integration: targets opcode-table entries where operand ordering or internal source-slot mapping matters; risk is positive-only coverage, but the wide mnemonic set makes it valuable for accidental operand-order regressions.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-swap.s`
- Purpose: smaller source-swapping/encoding-options companion focused on move instructions (`mov*`, `vmov*`) for XMM/YMM and both AT&T/Intel syntaxes.
- Dependencies/integration: useful for checking operand-order normalization on move-family instructions, especially scalar three-operand `vmovsd/vmovss`; study note is that it isolates simpler cases from the huge `-swap-2` matrix.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-vnni-int16.s`
- Purpose: positive AVX-VNNI-INT16 coverage for `vpdpwsud[s]`, `vpdpwusd[s]`, and `vpdpwuud[s]`, with XMM/YMM, memory forms, displacement boundaries, and Intel syntax mirrors.
- Dependencies/integration: exercises vector-width selection, signed/unsigned mnemonic families, and memory encoding limits; risk is no explicit encoding override tests here.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-vnni-int8.s`
- Purpose: positive AVX-VNNI-INT8 coverage for `vpdpbssd[s]`, `vpdpbsud[s]`, and `vpdpbuud[s]`, again across XMM/YMM, memory, displacement edges, and Intel syntax.
- Dependencies/integration: same role as the INT16 file but for byte-dot-product families; study note is the systematic signed/unsigned matrix built into mnemonic naming.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-vnni-inval.s`
- Purpose: negative AVX-VNNI test with `.arch .noavx512_vnni`, using masked/high-register/ZMM `vpdpbusds` forms that should be rejected.
- Dependencies/integration: validates feature disabling and EVEX-only form rejection together; risk is narrow mnemonic choice, though it is representative.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-vnni.s`
- Purpose: macro-driven positive AVX-VNNI test for `vpdpbusd`, `vpdpwssd`, `vpdpbusds`, `vpdpwssds`, plus explicit `{evex}`, `{vex}`, `{vex3}`, memory forms, high registers, and `.arch .avx_vnni`.
- Dependencies/integration: directly probes encoding-selection logic across front-end pseudo-prefixes; study note is that the file is about acceptance of multiple encodings, not just mnemonic availability.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-wig.s`
- Purpose: broad test of AVX WIG-class instructions where the W bit is ignored, spanning arithmetic, AES, converts, moves, pack/unpack, compare, and extraction/insertion, plus a few `{store}` annotations.
- Dependencies/integration: depends on the encoder picking legal WIG encodings irrespective of operand width semantics; risk is complexity, but it is a focused regression corpus for a subtle encoding class.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx.s`
- Purpose: central, very large AVX positive test covering packed/scalar AVX instructions, mask moves, converts, AES/PCLMUL/GFNI, insert/extract, memory forms, extreme addressing cases, syntax switching, and register-width variants.
- Dependencies/integration: key dependencies are `.allow_index_reg`, `.intel_syntax noprefix`, AVX opcode tables, SIB/displacement handling, and mnemonic alias resolution; this is effectively a cornerstone gas/i386 AVX parser/encoder regression file.
- Risks/study: breadth is strong but mostly positive-path; best studied as grouped patterns by operand form because the same structure repeats across families.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-256-bf16.s`
- Purpose: AVX10.2/256 BF16 feature matrix using `.arch generic64` and `.arch .avx10.2/256`, with `.irp` loops over arithmetic, FMA-style, unary math, immediate-control, compare, `vcomisbf16`, and `vfpclassbf16`, plus Intel syntax mirror.
- Dependencies/integration: depends on AVX10.2 BF16 mnemonics, mask/zero/broadcast forms, scalar-vs-vector memory sizing, and front-end macro expansion; risk is that macro-generated regularity can hide instruction-specific edge cases.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-256-cvt.s`
- Purpose: AVX10.2/256 conversion coverage for `vcvt2ps2phx`, `vcvtbiasph2*`, `vcvt2ph2*`, `vcvtph2*`, and `vcvthf82ph`, using broadcasts, masking, and width-changing destinations.
- Dependencies/integration: stresses mixed-width source/destination typing and suffix families (`bf8`, `hf8`, `s` variants), with a full Intel syntax duplicate; study note is that this file is mostly about operand-shape correctness, not arithmetic modes.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-256-media.s`
- Purpose: AVX10.2/256 media/dot-product coverage for promoted VNNI byte/word dot-product families, `vdpphps`, and `vmpsadbw`.
- Dependencies/integration: depends on AVX10.2/256 enabling EVEX-style masking/broadcast for these media operations; risk is limited negative coverage, but it complements the older AVX-VNNI files by checking AVX10.2 forms.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-256-miscs.s`
- Purpose: miscellaneous AVX10.2/256 coverage for `vminmax*`, scalar `vminmaxs*` with `{sae}`, `vmovd(.s)`, `vmovw(.s)`, and `vcomxs*`/`vucomxs*`.
- Dependencies/integration: tests new mixed scalar/vector mnemonics, immediate controls, broadcast cases, and SAE acceptance; study note is that it mixes arithmetic selection instructions with comparison/move oddities that are easy to overlook in opcode tables.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-256-satcvt.s`
- Purpose: AVX10.2/256 saturating and truncating conversion matrix, generated with `.irp` over signed/unsigned flavors for BF16/PH/PS/PD vector-to-int conversions and scalar `vcvttsd2*`/`vcvttss2*`.
- Dependencies/integration: depends on rounding/SAE forms, destination-width selection (`xmm`/`ymm`, GPR32/GPR64), and broadcast rules; risk is complexity of mnemonic synthesis, but it is valuable for feature-table completeness.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-256-sm4.s`
- Purpose: positive SM4 vector-instruction test for `vsm4key4` and `vsm4rnds4` on XMM/YMM with memory variants and Intel syntax mirrors.
- Dependencies/integration: unlike nearby AVX10.2 files it has no local `.arch` directive, so support is expected from the external test setup; study note is that this makes harness configuration a hidden dependency.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-512-bf16.s`
- Purpose: AVX10.2/512 BF16 counterpart to the 256 file, centered on ZMM-only vector arithmetic, FMA-style forms, unary math, immediate-control ops, `vcmpbf16`, and `vfpclassbf16`.
- Dependencies/integration: uses `.arch .avx10.2/512`, mask/zero/broadcast forms, and 512-bit displacement boundaries like `8128`; risk is mostly positive-only validation, but it clearly isolates 512-bit enablement.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-512-cvt.s`
- Purpose: AVX10.2/512 conversion coverage for `vcvt2ps2phx`, `vcvtbiasph2*`, `vcvt2ph2*`, `vcvtph2*`, and `vcvthf82ph`, including `{rn-sae}` on `vcvt2ps2phx`.
- Dependencies/integration: focuses on ZMM-to-YMM/XMM width changes, broadcasts, masks, and EVEX rounding controls; study note is the consistent use of max-size broadcast scales (`1to16`, `1to32`) for 512-bit mode.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-512-media.s`
- Purpose: AVX10.2/512 media coverage for ZMM dot-product byte/word families, `vdpphps`, and `vmpsadbw`.
- Dependencies/integration: exercises 512-bit AVX10.2 promotion of media instructions with broadcasts/masks and `8128`/`-8192` boundary displacements; risk is no syntax/feature negatives.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-512-miscs.s`
- Purpose: miscellaneous AVX10.2/512 file for `vminmax{bf16,pd,ph,ps}` with broadcast/mask/`{sae}` variants.
- Dependencies/integration: narrower than the 256 misc file and focused on vector forms only; study note is that it isolates 512-bit operand-shape rules for the new `vminmax*` family.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-512-satcvt.s`
- Purpose: AVX10.2/512 saturating/truncating conversion matrix over BF16/PH/PS/PD families using ZMM and YMM destinations, with `{rn-sae}` or `{sae}` where applicable.
- Dependencies/integration: stresses 512-bit broadcasts, mask/zero behavior, and result-width changes; risk is that macro-generated signed/unsigned permutations are hard to audit manually, so this is more completeness-oriented than readability-oriented.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-512-sm4.s`
- Purpose: positive ZMM SM4 coverage for `vsm4key4` and `vsm4rnds4` with memory forms and Intel syntax mirrors.
- Dependencies/integration: like the 256-bit SM4 file, it relies on harness-selected ISA enablement rather than local `.arch`; main study point is the 512-bit displacement boundary coverage.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-evex-promote.s`
- Purpose: tests AVX10.2/256 EVEX promotion of VNNI-int8/VNNI-int16 and `vmpsadbw`, comparing ordinary forms with explicit `{evex}` forms under `.arch .avx10.2/256`, `.avx_vnni_int8`, and `.avx_vnni_int16`.
- Dependencies/integration: directly targets encoding-promotion behavior rather than simple mnemonic acceptance; risk is limited operand diversity, but the before/after `{evex}` pairing is the important signal.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-sm4-inval.s`
- Purpose: negative SM4 test with `.arch .noavx10.2`, assembling `vsm4key4`/`vsm4rnds4` in ZMM/YMM/XMM forms that should fail.
- Dependencies/integration: validates that SM4 availability is tied to AVX10.2 feature gating; study note is that it complements the positive SM4 files whose enablement is otherwise implicit.
