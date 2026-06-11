## `sources/binutils-gdb/gas/testsuite/gas/i386/avx.s`
Purpose: monolithic 32-bit gas smoke test for VEX-era AVX-family syntax and encoding, in both AT&T and Intel syntaxes. Important config/symbols: `.allow_index_reg`, `_start`, late `.intel_syntax noprefix`, and comment blocks that group cases by operand schema rather than ISA chapter. Dependencies/integration: stresses i386 opcode tables, operand-order rewrites, memory-address parsing, implicit-size/default mnemonic handling, and mixed feature mnemonics like `vaes*`, `vgf2p8*`, `vpclmul*`. Risks/study notes: very broad but hard to localize failures; newer VEX extensions are mixed into a file named `avx.s`, so “AVX” here really means “large VEX instruction surface.”

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10-vsz.s`
Purpose: checks AVX10 vector-size restrictions by replaying a small mnemonic set under multiple `.arch` states. Important config/symbols: `.irp isa, default, .avx10.1/256, .avx10.1/128, .avx10.1`, `.warning "\isa"`, `.arch generic32`, then `.arch \isa`, plus both syntax modes. Dependencies/integration: validates width-gated aliases like `vcvtpd2phz`, `vcvtpd2phy`, `vcvtpd2psy`, `vfpclasspsy`, `vfpclasspsz`, and broadcast legality. Risks/study notes: semantics depend entirely on `.arch` state; this is a compact repro file for vector-size policy, not general instruction coverage.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-1.s`
Purpose: wrapper that reruns shared AVX-512F VL coverage under `.arch .avx10.1/256`. Important config/symbols: `.arch generic32`, `.arch .avx10.1/256`, `.include "avx512f_vl.s"`. Dependencies/integration: real instruction coverage is delegated to the included file; this file mainly validates AVX10.1 feature inheritance. Risks/study notes: standalone value is architectural setup only, so failures here usually mean include-content incompatibility or `.arch` gating regressions.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-2.s`
Purpose: AVX10.1/256 wrapper for AVX-512BW VL tests. Important config/symbols: same two `.arch` directives, then `.include "avx512bw_vl.s"`. Dependencies/integration: ensures BW VL mnemonics remain legal when exposed through AVX10.1/256. Risks/study notes: coverage detail is external; useful mainly as a compatibility toggle.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-3.s`
Purpose: AVX10.1/256 wrapper for AVX-512DQ VL tests. Important config/symbols: `.arch generic32`, `.arch .avx10.1/256`, `.include "avx512dq_vl.s"`. Dependencies/integration: checks DQ VL instruction acceptance via AVX10.1. Risks/study notes: another thin architecture-mapping file; behavior is dominated by the included fragment.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-4.s`
Purpose: AVX10.1/256 wrapper for AVX-512 FP16 VL coverage. Important config/symbols: `.include "avx512_fp16_vl.s"` after `.arch .avx10.1/256`. Dependencies/integration: ties AVX10.1/256 to FP16 VL parser/encoder support. Risks/study notes: if FP16 VL changes syntax state internally, this file itself gives no clues; only the include path matters.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-5.s`
Purpose: aggregates several AVX-512 VL subfeature fragments under AVX10.1/256. Important config/symbols: includes `avx512bitalg_vl.s`, `avx512cd_vl.s`, `avx512ifma_vl.s`, `avx512vbmi_vl.s`, `avx512vbmi2_vl.s`, `avx512vnni_vl.s`, `avx512_bf16_vl.s`, `avx512_vpopcntdq_vl.s`, with repeated `.att_syntax prefix`. Dependencies/integration: validates that many VL feature sets map into AVX10.1/256. Risks/study notes: repeated syntax resets imply included files may mutate parser state; this wrapper is about test hygiene as much as ISA gating.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-gfni.s`
Purpose: AVX10.1/256 + GFNI compatibility wrapper. Important config/symbols: `.arch .avx10.1/256`, `.arch .gfni`, `.include "avx512vl_gfni.s"`. Dependencies/integration: confirms GFNI VL instructions are available when both AVX10.1/256 and GFNI are enabled. Risks/study notes: only architecture layering is visible here.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-vaes.s`
Purpose: AVX10.1/256 + VAES compatibility wrapper. Important config/symbols: `.arch .vaes`, `.include "avx512vl_vaes.s"`. Dependencies/integration: exercises VAES VL availability through AVX10.1/256. Risks/study notes: another setup-only file; real mnemonic coverage is external.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-vpclmulqdq.s`
Purpose: AVX10.1/256 + VPCLMULQDQ compatibility wrapper. Important config/symbols: `.arch .vpclmulqdq`, `.include "avx512vl_vpclmulqdq.s"`. Dependencies/integration: validates that carry-less multiply VL forms compose correctly with AVX10.1/256. Risks/study notes: no standalone instruction samples here.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-512-1.s`
Purpose: wrapper for full-width AVX-512F coverage under AVX10.1. Important config/symbols: `.arch generic32`, `.arch .avx10.1`, `.include "avx512f.s"`. Dependencies/integration: maps AVX10.1 default width to 512-bit AVX-512F behavior. Risks/study notes: minimal but important for architecture aliasing.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-512-2.s`
Purpose: AVX10.1 wrapper for AVX-512BW. Important config/symbols: `.include "avx512bw.s"`. Dependencies/integration: checks BW feature inheritance at 512-bit width. Risks/study notes: wrapper only.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-512-3.s`
Purpose: AVX10.1 wrapper for AVX-512DQ. Important config/symbols: `.include "avx512dq.s"`. Dependencies/integration: ensures DQ instructions remain accepted via AVX10.1. Risks/study notes: same thin role as the other wrappers.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-512-4.s`
Purpose: AVX10.1 wrapper for full-width AVX-512 FP16 tests. Important config/symbols: `.include "avx512_fp16.s"`. Dependencies/integration: confirms FP16 support is visible through AVX10.1. Risks/study notes: useful when width-dependent FP16 regressions appear.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-512-5.s`
Purpose: aggregates several AVX-512 full-width feature fragments under AVX10.1. Important config/symbols: includes `avx512bitalg.s`, `avx512cd.s`, `avx512ifma.s`, `avx512vbmi.s`, `avx512vbmi2.s`, `avx512vnni.s`, `avx512_bf16.s`, `avx512_vpopcntdq.s`, with repeated `.att_syntax prefix`. Dependencies/integration: broad feature-inheritance test for AVX10.1. Risks/study notes: syntax resets suggest stateful include fragments; debugging usually requires opening the included sources.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-512-gfni.s`
Purpose: AVX10.1 + GFNI wrapper at 512-bit width. Important config/symbols: `.arch .gfni`, `.include "avx512f_gfni.s"`. Dependencies/integration: validates GFNI full-width forms under AVX10.1. Risks/study notes: architecture composition only.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-512-vaes.s`
Purpose: AVX10.1 + VAES wrapper at 512-bit width. Important config/symbols: `.arch .vaes`, `.include "avx512f_vaes.s"`. Dependencies/integration: checks VAES full-width exposure via AVX10.1. Risks/study notes: thin but important for feature gating.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-512-vpclmulqdq.s`
Purpose: AVX10.1 + VPCLMULQDQ wrapper at 512-bit width. Important config/symbols: `.arch .vpclmulqdq`, `.include "avx512f_vpclmulqdq.s"`. Dependencies/integration: verifies carry-less multiply full-width instructions under AVX10.1. Risks/study notes: all semantic coverage lives in the include.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-256-bf16.s`
Purpose: dense AVX10.2/256 BF16 arithmetic and classification coverage. Important config/symbols: `.arch .avx10.2/256`, `_start`, `_intel`, and heavy `.irp` expansion over arithmetic ops, FMA patterns (`132/213/231`), unary ops, immediates, compares, `vcomisbf16`, and `vfpclassbf16`. Dependencies/integration: stresses EVEX masks, `{z}`, broadcast counts, displacement limits, and operand-width aliases in both syntaxes. Risks/study notes: macro-generated mnemonics are easy to misread; this is a strong source for understanding how BF16 vector widths change broadcast factors (`1to8` vs `1to16`).

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-256-cvt.s`
Purpose: AVX10.2/256 conversion coverage across PS/PH/BF8/HF8 families. Important config/symbols: tests `vcvt2ps2phx`, `vcvtbiasph2{bf8,bf8s,hf8,hf8s}`, `vcvt2ph2*`, `vcvtph2*`, and `vcvthf82ph`, again in both syntaxes and with masked/broadcast memory forms. Dependencies/integration: exercises width-crossing destination rules and newer packed low-precision format mnemonics. Risks/study notes: the file is valuable because the naming scheme is non-obvious; several instructions change source/destination widths asymmetrically.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-256-media.s`
Purpose: media and dot-product coverage for AVX10.2/256. Important config/symbols: `.irp` over `vpdpb*`, `vpdpw*`, plus `vdpphps` and `vmpsadbw`, with masks, broadcasts, and boundary displacements in both syntaxes. Dependencies/integration: validates EVEX-promoted packed integer/fp16 media ops under 128/256-bit widths. Risks/study notes: signedness suffix composition (`ss/su/uu` and optional trailing `s`) is easy to regress in mnemonic tables.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-256-miscs.s`
Purpose: mixed AVX10.2/256 coverage for new min/max, compare, and move forms. Important config/symbols: `vminmax{bf16,pd,ph,ps}`, scalar `vminmaxs{d,h,s}`, `vmovd(.s)`, `vmovw(.s)`, `vcomxs*`/`vucomxs*`, and SAE forms. Dependencies/integration: checks parser handling of immediates, SAE ordering, scalar vs vector mnemonics, and broadcast shapes. Risks/study notes: many nearly identical suffix families live here; it is a parser-differentiation test more than an algorithmic one.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-256-satcvt.s`
Purpose: saturating and truncating AVX10.2/256 conversion coverage from BF16/PH/PS/PD into integer forms. Important config/symbols: `.irp u, "", u` toggles signed/unsigned families; tests `vcvt*2ibs`, `vcvtt*2ibs`, `vcvttpd2*dqs/qqs`, `vcvttps2*dqs/qqs`, and scalar `vcvttsd2*sis`/`vcvttss2*sis`. Dependencies/integration: stresses suffix composition, mask decorators, scalar SAE, and width-dependent broadcast legality. Risks/study notes: one of the densest mnemonic-concatenation files; good for studying naming conventions, harder for pinpoint debugging.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-256-sm4.s`
Purpose: positive SM4 instruction coverage for 128/256-bit EVEX forms. Important config/symbols: explicit `{evex}` prefixes on `vsm4key4` and `vsm4rnds4`, plus AT&T/Intel syntax halves and displacement edge cases. Dependencies/integration: validates EVEX parser selection and operand sizing for SM4 round/key instructions. Risks/study notes: unlike neighboring AVX10.2 files, no `.arch` directive is visible here, so harness context matters when interpreting failures.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-512-bf16.s`
Purpose: zmm-wide BF16 arithmetic/classification coverage under `.arch .avx10.2/512`. Important config/symbols: same `.irp` pattern as the 256-bit BF16 file, but only ZMM forms and `1to32` broadcasts. Dependencies/integration: checks scaling of EVEX masks, compressed displacements, and broadcast counts for full-width vectors. Risks/study notes: width-only variants like this are where off-by-one broadcast or disp8 factor bugs usually surface.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-512-cvt.s`
Purpose: zmm-wide AVX10.2 conversion coverage. Important config/symbols: adds `{rn-sae}` on `vcvt2ps2phx`, uses ZMM sources with YMM intermediate destinations for some low-precision conversions, and tests `vcvthf82ph` into ZMM. Dependencies/integration: validates full-width conversion encodings and rounding-control placement. Risks/study notes: mixed destination widths (`zmm` source to `ymm` result) are the main thing to watch.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-512-media.s`
Purpose: zmm-wide media/dot-product coverage. Important config/symbols: `.irp` for `vpdpb*`, `vpdpw*`, plus `vdpphps` and `vmpsadbw`, with `1to16` broadcasts and 8128/8192 displacement boundaries. Dependencies/integration: checks full-width EVEX operand parsing and compressed displacement scaling. Risks/study notes: structurally mirrors the 256-bit file; regressions often show up first as one width working and the other failing.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-512-miscs.s`
Purpose: zmm-wide miscellaneous AVX10.2 coverage centered on `vminmax*`. Important config/symbols: vector `vminmax{bf16,pd,ph,ps}`, some `{sae}` forms, and full-width broadcast variants. Dependencies/integration: exercises full-width scalar-control parsing and broadcast factor validation. Risks/study notes: narrower companion file includes scalar compare/move coverage; this one is focused on vector min/max scaling.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-512-satcvt.s`
Purpose: zmm-wide saturating/truncating conversion coverage. Important config/symbols: signed/unsigned `.irp` loop, `{rn-sae}` and `{sae}` variants on selected conversion families, and mixed-width destinations like `vcvttpd2*dqs -> ymm`. Dependencies/integration: validates AVX10.2 full-width conversion tables and scalar-control modifiers. Risks/study notes: width changes inside the same mnemonic family are the main subtlety.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-512-sm4.s`
Purpose: zmm-wide SM4 positive coverage. Important config/symbols: only `vsm4key4` and `vsm4rnds4`, in both syntaxes, with full-width displacement edge cases. Dependencies/integration: checks that full-width SM4 forms assemble without explicit `{evex}` decoration. Risks/study notes: minimal file, but useful for separating “SM4 exists” from “SM4 EVEX-promoted VL exists.”

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-evex-promote.s`
Purpose: verifies that AVX10.2 can promote certain VNNI and `vmpsadbw` instructions to EVEX encodings. Important config/symbols: `.arch .avx10.2/256`, `.arch .avx_vnni_int16`, `.arch .avx_vnni_int8`, with paired plain and `{evex}` forms. Dependencies/integration: tests encoder-selection logic, not just mnemonic legality. Risks/study notes: ambiguous default encoding choice is the likely failure mode here.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-sm4-inval.s`
Purpose: negative test for SM4 when AVX10.2 is explicitly disabled. Important config/symbols: `.arch .noavx10.2`, then illegal zmm and `{evex}` xmm/ymm `vsm4key4`/`vsm4rnds4` forms. Dependencies/integration: ensures feature gating rejects SM4 under the wrong architecture. Risks/study notes: expected diagnostics are not shown, so this relies on external `.d` expectation files.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx2-wig.s`
Purpose: compact AVX2 WIG coverage in AT&T syntax only. Important config/symbols: `_start` and a dense list of YMM integer ops, broadcasts, moves, shifts, shuffles, and arithmetic that should ignore W in encoding selection. Dependencies/integration: good sanity pass over AVX2 opcode-table enablement without syntax-mode noise. Risks/study notes: narrower than `avx2.s`, but easier to use as a focused regression target.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx2.s`
Purpose: broad AVX2 coverage for both syntaxes. Important config/symbols: tests `vpmaskmov*`, `vpermpd/q`, `vpermd/ps`, variable shifts, `vbroadcast*`, `vinserti128`/`vextracti128`, and `vmovntdqa`; switches to `.intel_syntax noprefix` midway. Dependencies/integration: validates operand order rewriting, memory-size inference, and broadcast/register source rules for core AVX2. Risks/study notes: comments are operand-shape oriented, which makes this a good parser study file.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx256int.s`
Purpose: exhaustive 256-bit integer AVX/VEX coverage in both syntaxes. Important config/symbols: large sets of packed arithmetic, compare, unpack, sign/zero extend, variable shifts from XMM controls, shuffle immediates, and `vpmovmskb`. Dependencies/integration: stresses VEX integer instruction parsing and YMM-width operand tables across AT&T/Intel orderings. Risks/study notes: highly repetitive monolith; excellent coverage map, poor failure locality.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_4fmaps-warn.s`
Purpose: warning-oriented semantic test for invalid register-group usage on AVX512_4FMAPS instructions. Important config/symbols: enumerates `v4fmaddps`, `v4fnmaddps`, `v4fmaddss`, `v4fnmaddss` over `%zmm0`..`%zmm4` or `%xmm0`..`%xmm4`. Dependencies/integration: checks register-group validation beyond ordinary syntax parsing. Risks/study notes: expected warnings are external; this file exists to make the assembler complain.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_4fmaps.s`
Purpose: positive AVX512_4FMAPS coverage. Important config/symbols: tests mask and zero decorators, large/disp8-friendly displacements, AT&T and Intel syntax, and the unusual XMM-sized memory source in Intel syntax despite ZMM/XMM register-group semantics. Dependencies/integration: validates special operand-format handling for 4FMAPS. Risks/study notes: good file for disp8 compression and grouped-register semantics.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_4vnniw-warn.s`
Purpose: warning test for invalid register-group use on AVX512_4VNNIW instructions. Important config/symbols: `vp4dpwssd` and `vp4dpwssds` across `%zmm0`..`%zmm4`. Dependencies/integration: assembler must reject semantically invalid grouped-register starts. Risks/study notes: like other `-warn` files, no expected output is embedded.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_4vnniw.s`
Purpose: positive AVX512_4VNNIW coverage. Important config/symbols: `vp4dpwssd` and `vp4dpwssds`, mask/zero decorators, displacement edge cases, and Intel XMMWORD memory spelling. Dependencies/integration: validates grouped-register operand encoding plus disp8 behavior. Risks/study notes: structurally parallel to `avx512_4fmaps.s`, so differences are mainly ISA-specific.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_bf16.s`
Purpose: zmm-only AVX512_BF16 positive coverage. Important config/symbols: `vcvtne2ps2bf16`, `vcvtneps2bf16`, `vdpbf16ps`, masks, `{1to16}` broadcast, disp8 boundaries, and Intel `DWORD BCST` spellings. Dependencies/integration: checks EVEX BF16 enablement and broadcast syntax in both syntaxes. Risks/study notes: VL coverage is deliberately split into separate files.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_bf16_vl-inval.s`
Purpose: negative BF16 VL test using x86-64 registers/addressing inside the i386 suite. Important config/symbols: illegal `%rbp/%r14/%rcx` AT&T operands and Intel `[rcx]` forms. Dependencies/integration: likely ensures 32-bit mode rejects these address forms and/or specific disp8 interpretations. Risks/study notes: this is a mode-validity test more than a BF16 semantics test.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_bf16_vl.s`
Purpose: AVX512 BF16 VL positive coverage for XMM/YMM widths. Important config/symbols: `vcvtne2ps2bf16` in xmm/ymm forms, `vcvtneps2bf16` with x/y aliases, `vdpbf16ps`, masks, broadcasts, and displacement boundaries in both syntaxes. Dependencies/integration: validates width-specific BF16 operand rules below ZMM size. Risks/study notes: alias mnemonics and broadcast spellings are the main details to study here.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_bmm.s`
Purpose: positive AVX512_BMM coverage without VL. Important config/symbols: `.arch .noavx512vl`, `vbmacor16x16x16`, `vbmacxor16x16x16`, and masked `vbitrevb` with boundary displacements. Dependencies/integration: tests new bit-matrix multiply/bit-reverse opcode acceptance in zmm-only mode. Risks/study notes: AT&T-only in the visible snippet, so syntax-mode coverage is narrower than many neighboring files.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_bmm_vl-inval.s`
Purpose: negative test proving some BMM ops are illegal in XMM VL form. Important config/symbols: only two lines, `vbmacor16x16x16 %xmm1, %xmm2, %xmm3` and `vbmacxor16x16x16 %xmm1, %xmm2, %xmm3`. Dependencies/integration: isolates width-gating errors for VL support. Risks/study notes: tiny but precise; failures are easy to interpret.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_bmm_vl.s`
Purpose: positive VL companion for BMM. Important config/symbols: YMM `vbmacor16x16x16`/`vbmacxor16x16x16` plus XMM/YMM `vbitrevb`, masks, and disp8-style boundaries. Dependencies/integration: verifies which BMM instructions gain VL support and at what widths. Risks/study notes: notable asymmetry: `vbmac*` is YMM here, while `vbitrevb` exists at XMM and YMM.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_fp16-inval-bcast.s`
Purpose: negative test for illegal FP16 broadcast factors. Important config/symbols: invalid `{1to16}`, `{1to32}`, `{1to64}`, `{1to8}`, `{1to4}` forms applied to conversions, compares, fused arithmetic, and complex FP16 ops in both syntaxes. Dependencies/integration: semantic validation of broadcast width, not general opcode parsing. Risks/study notes: this is a pure “reject the wrong broadcast” file; similar mnemonics are valid elsewhere with different counts.
