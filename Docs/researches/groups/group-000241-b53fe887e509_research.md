## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx2-wig.s`
- Purpose: positive assembler coverage for AVX2 integer instructions whose encoding uses WIG semantics; it checks that GAS accepts the full instruction family in 64-bit mode.
- Important symbols/config: only `.text` and `_start:`; all operands are register/memory/immediate forms in AT&T syntax, centered on `%ymm4/%ymm6/%ymm2` and `%rcx`.
- Dependencies: relies on x86-64 AVX2 instruction parsing/encoding, especially WIG handling for ops like `vmovntdqa`, `vpabs*`, `vpmovsx*`, `vpmovzx*`, `vpsll*`, `vpsrl*`, `vpalignr`, `vpblendw`.
- Integration role: acts as a dense opcode acceptance corpus inside `gas/testsuite/gas/i386`, likely paired with expected disassembly/object output elsewhere in the testsuite.
- Risks: no Intel-syntax mirror here; no negative cases; no explicit expected bytes in-file, so regressions in exact encoding vs mere acceptance must be caught by companion test harness files not shown.
- Study notes: this file is useful as an inventory of AVX2 256-bit integer ops that gained VEX-encoded YMM forms and immediate-shift/shuffle variants.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx2.s`
- Purpose: broad positive coverage for baseline x86-64 AVX2 instructions across operand classes, including masked moves, permutes, broadcasts, inserts/extracts, and variable shifts.
- Important symbols/config: `_start:` plus a mid-file `.intel_syntax noprefix`; comments group tests by operand shape, which is the real structure of the file.
- Dependencies: exercises both AT&T and Intel parsers, memory-width inference (`XMMWORD/YMMWORD/BYTE/WORD/DWORD/QWORD PTR`), immediates, and register-width-specific forms.
- Integration role: canonical syntax/operand-form test for GAS’s AVX2 frontend, ensuring the same instruction family assembles under both dialects and multiple memory spellings.
- Risks: mostly acceptance-oriented; many instructions are tested only on representative operands, so edge conditions like bad masking/broadcast combinations are outside scope.
- Study notes: the operand-shape comments are valuable for understanding GAS’s internal operand matcher; compare this file with `x86-64-avx256int.s` for the older AVX integer subset vs newer AVX2 additions.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx256int.s`
- Purpose: exhaustive positive coverage for 256-bit integer AVX instructions, including arithmetic, comparisons, shuffles, sign/zero extension, blends, shifts, and register-to-GPR moves.
- Important symbols/config: `_start:` plus `.intel_syntax noprefix`; explicit separation of AT&T and Intel spellings; includes both `%ecx` and `%rcx` destinations for `vpmovmskb`.
- Dependencies: depends on GAS correctly distinguishing 128-bit control sources vs 256-bit data destinations, immediate vs variable shifts, mem/register alternates, and Intel size qualifiers.
- Integration role: one of the main operand-matrix tests for YMM integer encodings; it complements `x86-64-avx2.s` by covering the larger AVX integer corpus and more alternate forms.
- Risks: very repetitive, so omissions are easy to miss; absence of inline expected errors means illegal encodings are delegated to separate `*-bad`/`*-inval` files.
- Study notes: this file is effectively a catalog of AVX integer forms and a good reference for which ops take `xmm/mem128` controls vs `ymm/mem256` data.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_4fmaps-warn.s`
- Purpose: warning-path coverage for AVX512_4FMAPS register-group rules.
- Important symbols/config: no `_start:` needed; only `v4fmaddps` and `v4fnmaddps` with `%zmm0` through `%zmm4` as the grouped source register and `%zmm10` as destination.
- Dependencies: depends on GAS semantic validation beyond syntax, specifically the special contiguous register-group requirement for 4FMAPS instructions.
- Integration role: negative companion to the positive `x86-64-avx512_4fmaps.s`; it likely expects warnings rather than hard errors from the testsuite driver.
- Risks: without the expected stderr file, the precise warning condition is inferred only from the comment; coverage is limited to one destination register and one memory operand shape.
- Study notes: this file shows that some EVEX instructions impose register-group semantics that the assembler checks independently of opcode spelling.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_4fmaps.s`
- Purpose: positive coverage for AVX512_4FMAPS instructions in 64-bit mode.
- Important symbols/config: `_start:` and later `.intel_syntax noprefix`; tests `v4fmaddps`, `v4fnmaddps`, `v4fmaddss`, `v4fnmaddss` with masks, zeroing, large displacements, and Disp8 boundary cases.
- Dependencies: requires GAS support for AVX512 masking syntax, EVEX compressed displacement handling, memory-only third operands, and both AT&T/Intel dialects.
- Integration role: acceptance/regression test for the 4FMAPS extension and its special memory operand width (`XMMWORD PTR` in Intel syntax despite ZMM/XMM register destinations).
- Risks: only positive forms are present; special register-group invalid cases are split to the warning file, so reading both is necessary for full behavior.
- Study notes: the explicit `0x7f0/0x800/-0x800/-0x810` cases are there to probe compressed-disp encoding boundaries, not algorithmic behavior.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_4vnniw.s`
- Purpose: positive coverage for AVX512_4VNNIW dot-product instructions in 64-bit mode.
- Important symbols/config: `_start:` then `.intel_syntax noprefix`; only `vp4dpwssd` and `vp4dpwssds`, with masks, zeroing, large indexed addressing, and Disp8 boundary offsets.
- Dependencies: depends on EVEX parsing, mask handling, memory-source forms, and correct compressed displacement scaling for the instruction’s XMM memory operand.
- Integration role: narrow extension-specific assembler test, parallel in structure to the 4FMAPS file.
- Risks: no invalid-group or illegal-width cases here; semantic rejection coverage must live in separate files not shown.
- Study notes: the instruction family is tiny; this file is mainly about operand legality and encoding boundaries rather than breadth.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_bf16.s`
- Purpose: positive assembler coverage for AVX512_BF16 instructions without VL forms.
- Important symbols/config: `_start:` plus `.intel_syntax noprefix`; covers `vcvtne2ps2bf16`, `vcvtneps2bf16`, and `vdpbf16ps` with masks, `{z}`, scalar broadcast notation, and Disp8 edge displacements.
- Dependencies: requires AVX-512 mask/broadcast syntax, BF16 opcode recognition, and correct register-width pairing such as `zmm -> ymm` destination narrowing.
- Integration role: baseline BF16 acceptance test for full-width AVX-512 encodings, especially memory broadcast spellings in both dialects.
- Risks: only legal forms; VL-specific legality is delegated to the `*_vl*` files.
- Study notes: useful for seeing the BF16 operand model: conversion ops narrow FP32 vectors to BF16-packed destinations, while `vdpbf16ps` stays ZMM-wide.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_bf16_vl-inval.s`
- Purpose: negative coverage for illegal AVX512{BF16,VL} XMM-width `vcvtneps2bf16` memory forms.
- Important symbols/config: `_start:` and `.intel_syntax noprefix`; tests masked and Disp8-like memory operands for `%xmm30`.
- Dependencies: depends on GAS rejecting operand-width/encoding combinations that look syntactically plausible.
- Integration role: complements the positive VL BF16 file by pinning down disallowed XMM memory-source cases.
- Risks: only one mnemonic is exercised; if other BF16 VL instructions share the same constraint, they are not covered here.
- Study notes: the file name signals “inval”, and the chosen displacements imply the invalidity is not just syntax but encoding-width legality.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_bf16_vl.s`
- Purpose: positive coverage for AVX512_BF16 with AVX512VL, adding XMM/YMM forms and alternate broadcast spellings.
- Important symbols/config: `_start:` and `.intel_syntax noprefix`; includes `vcvtne2ps2bf16`, `vcvtneps2bf16` plus `vcvtneps2bf16x/y` aliases, and `vdpbf16ps`.
- Dependencies: relies on VL width selection, broadcast cardinalities (`{1to4}`, `{1to8}`), mask/zeroing syntax, and Intel `DWORD BCST` spellings.
- Integration role: verifies that GAS accepts BF16 instructions across reduced vector lengths and alias mnemonics, not just full ZMM encodings.
- Risks: alias coverage is positive-only; incorrect alias normalization would need disassembly/expected-output checks outside this file.
- Study notes: this is the key reference for how BF16 VL encodings scale broadcast counts and destination widths.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_bmm-bad.s`
- Purpose: low-level negative encoding test for illegal AVX512_BMM EVEX length settings.
- Important symbols/config: uses `.insn EVEX...` directly rather than mnemonic forms; comments document the intended illegal condition: `EVEX.L'L = 0`.
- Dependencies: depends on GAS `.insn` support and EVEX semantic validation after raw instruction construction.
- Integration role: catches backend validation bugs that mnemonic parsing alone cannot express, especially around reserved EVEX length combinations.
- Risks: very narrow; only two opcodes are checked and only through manual encoding.
- Study notes: `.insn` is used here specifically to bypass front-end mnemonic restrictions and probe forbidden encoded states.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_bmm.s`
- Purpose: positive coverage for full-width AVX512_BMM instructions.
- Important symbols/config: label `bmm:`; `.arch .noavx512vl` forces non-VL context; tests `vbmacor16x16x16`, `vbmacxor16x16x16`, and `vbitrevb` with mask/zeroing and displacement boundaries.
- Dependencies: depends on `.arch` feature gating, EVEX full-width forms, memory operands, and mask syntax for unary `vbitrevb`.
- Integration role: establishes legal non-VL BMM forms and contrasts with the invalid VL file.
- Risks: Intel syntax is absent here; address operands use 32-bit register names in memory expressions inside an x86-64 test, so the assembler’s accepted compatibility behavior is implicitly part of coverage.
- Study notes: the `.arch .noavx512vl` line is the key configuration detail; it makes the file explicitly about ZMM-only availability.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_bmm_vl-inval.s`
- Purpose: negative coverage for illegal XMM-width use of BMM multiply-accumulate instructions under AVX512VL.
- Important symbols/config: minimal `_start:` body with just `vbmacor16x16x16` and `vbmacxor16x16x16` on XMM registers.
- Dependencies: relies on GAS knowing that VL support does not extend these two instructions down to XMM width.
- Integration role: semantic guardrail paired with the positive VL file.
- Risks: does not test YMM illegality because YMM is legal in the VL positive file; unary `vbitrevb` invalid cases are not covered here.
- Study notes: a very targeted file; the absence of extra forms shows the width itself is the issue.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_bmm_vl.s`
- Purpose: positive coverage for legal AVX512_BMM + AVX512VL forms.
- Important symbols/config: label `bmm:`; uses YMM for `vbmacor16x16x16`/`vbmacxor16x16x16` and both XMM/YMM for `vbitrevb`, including masked unary forms and Disp8 boundaries.
- Dependencies: depends on GAS width-specific feature gating and EVEX mask parsing for VL encodings.
- Integration role: demonstrates the subset of BMM instructions that actually participate in VL, complementing both the non-VL file and the XMM-invalid file.
- Risks: no Intel-syntax mirror; no raw `.insn` checks for VL encodings.
- Study notes: contrast this with `x86-64-avx512_bmm.s`: `vbitrevb` scales to XMM/YMM, but the MAC ops stop at YMM under VL.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_fp16-bad.s`
- Purpose: negative encoding tests for AVX512-FP16 instructions with illegal register reuse between destination and source operands.
- Important symbols/config: all cases use `.insn EVEX...`; comments state the violation explicitly for `vfcmaddcph` and `vfcmaddcsh`.
- Dependencies: depends on post-parse semantic checks for operand distinctness, including both vector and scalar forms.
- Integration role: backend-focused negative test that bypasses mnemonic validation paths.
- Risks: only a handful of instructions are covered; other FP16 complex-arithmetic mnemonics with the same constraint may rely on separate tests.
- Study notes: distinct-register constraints are important enough that the suite checks them both through `.insn` here and through mnemonic forms in `*-inval-register.s`.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_fp16-inval-bcast.s`
- Purpose: negative coverage for illegal broadcast counts on AVX512-FP16 instructions.
- Important symbols/config: `_start:` and `.intel_syntax noprefix`; mixes conversion, compare, FMA, and complex arithmetic instructions with intentionally wrong `{1toXX}` sizes.
- Dependencies: depends on GAS validating broadcast multiplicity against element width and vector length, not just accepting `{1toN}` syntactically.
- Integration role: semantic rejection test for one of the more error-prone EVEX features in the FP16 extension.
- Risks: diagnostics may vary by mnemonic; without expected stderr we only know the high-level invalidity from comments.
- Study notes: good file for learning which broadcast sizes belong to half, single, and complex-half operand families.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_fp16-inval-register.s`
- Purpose: negative mnemonic-level coverage for FP16 complex arithmetic when destination and source operands alias illegally.
- Important symbols/config: `_start:` only; uses `vfcmaddcph`, `vfcmaddcsh`, `vfmaddcph`, `vfmaddcsh`, `vfcmulcph`, `vfcmulcsh`, `vfmulcph`, `vfmulcsh`.
- Dependencies: depends on GAS semantic operand checks during normal mnemonic parsing, including SAE-decorated variants.
- Integration role: front-end counterpart to `x86-64-avx512_fp16-bad.s`, ensuring user-facing syntax rejects the same aliasing errors.
- Risks: limited to register-equality failures; memory-source variants and other distinctness combinations are not explored.
- Study notes: these instructions appear to have stricter operand aliasing rules than ordinary ternary FP ops.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_fp16.s`
- Purpose: very broad positive coverage for AVX512-FP16 in 64-bit mode across arithmetic, conversions, comparisons, complex arithmetic, classification, rounding, scaling, reciprocals, moves, and integer conversions.
- Important symbols/config: `_start:` followed by a large `.intel_syntax noprefix` mirror; systematic use of masks, `{z}`, `{sae}`/`{rn-sae}`, broadcasts, large indexed addresses, and Disp8 boundary offsets for different element sizes.
- Dependencies: stresses almost every FP16-specific parser path in GAS: scalar vs packed forms, immediate-controlled ops, GPR destinations/sources, alias mnemonics like `...x`, `...z`, memory broadcast width, and compressed displacement rules.
- Integration role: flagship acceptance matrix for the FP16 extension; it likely serves as the central regression file when opcode tables or EVEX operand rules change.
- Risks: sheer size makes omissions and accidental duplication easy; correctness of exact encodings is external to this file; negative behaviors are split into separate bad/inval files.
- Study notes: the displacement values are intentionally scaled to element size and vector width; this file is best read as an operand/encoding catalog, not an algorithmic example set.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_fp16_pseudo_ops.s`
- Purpose: exhaustive positive coverage for FP16 compare pseudo-op mnemonics that encode specific compare immediates.
- Important symbols/config: `_start:` then `.intel_syntax noprefix`; covers packed `...ph` and scalar `...sh` compare aliases, masked and SAE forms, memory/broadcast variants, and boundary displacements.
- Dependencies: depends on GAS alias expansion from mnemonic suffixes like `vcmpeq_oqph`, `vcmpnlt_uqsh`, etc., into the underlying compare opcode plus immediate selector.
- Integration role: protects the pseudo-op table and dialect-specific spelling logic, separate from the base `vcmpph/vcmpsh` forms already exercised in `x86-64-avx512_fp16.s`.
- Risks: focused on acceptance only; if a pseudo-op maps to the wrong immediate, detection depends on expected disassembly/object comparisons not visible here.
- Study notes: this file is effectively a complete dictionary of FP16 compare aliases and a good reference for ordered/unordered, signaling/quiet, and true/false mnemonic families.
