## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/eorbt.s`
Purpose: positive MC/disassembly coverage for `eorbt` across `.b/.h/.s/.d`, plus a legal `movprfx` prefix case. Important config is the multi-path `RUN` matrix: accept with `+sve2` and `+sme`, reject without features, round-trip through `llvm-objdump`, and show `<unknown>` when disassembling without SVE2. Integration role is backend encoding/feature-gating regression coverage for bytes like `0x451f9020`; main risk is brittleness to encoding or feature-diagnostic wording changes. Study note: this file demonstrates that `eorbt` is shared between SVE2 and SME, and that unpredicated `movprfx` is considered compatible here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/eortb-diagnostics.s`
Purpose: negative parser/validator coverage for `eortb`. It checks invalid mixed element widths and the special hazard rule forbidding `eortb` after predicated `movprfx`, using exact FileCheck matches on diagnostic text. Integration role is assembler semantic validation, not encoding; risk is tight coupling to precise error wording and line-number-relative checks. Study note: the file makes the MOVPRFX rule explicit: predicated prefix yields “unpredictable,” and the suggested fix is unpredicated `movprfx`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/eortb.s`
Purpose: positive encoding/disassembly coverage for `eortb` on all lane widths, mirroring `eorbt.s` but for the `eortb` opcode family. Dependencies are `llvm-mc`, `llvm-objdump`, and `FileCheck`, with acceptance under `+sve2`/`+sme` and explicit rejection otherwise. Integration role is to lock the assembled bytes such as `0x451f9420` and ensure disassembly falls back to `<unknown>` without SVE2; risk is backend opcode-table drift. Study note: compare against `eorbt.s`; the structure is identical and only the opcode field differs.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ext-diagnostics.s`
Purpose: negative tests for SVE2 `ext`, covering illegal element widths, immediate bounds, malformed vector lists, mismatched suffixes, and MOVPRFX incompatibility. Important symbols are the vector-list forms `{ z1.b, z2.b }`, immediate range `[0,255]`, and checks for exact diagnostics like “vector register expected” or “mismatched register size suffix.” Integration role is operand-shape validation for a more complex syntax than plain triadic ops; risk is that parser refactors can change which diagnostic fires first. Study note: this file shows `ext` only accepts `.b` and exactly two consecutive-like Z registers in list syntax, not arbitrary NEON `v` registers.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ext.s`
Purpose: positive MC tests for SVE2 `ext` byte-lane extraction with legal vector-list syntax and immediate extremes (`#0`, `#255`). The `RUN` matrix verifies assembly with `+sve2`/`+sme`, rejection without the feature, round-trip object disassembly, and `<unknown>` under `-sve2`. Integration role is encoding lock-in for list-form instructions; risk is narrow sample coverage because only `.b` forms and two immediates are exercised. Study note: `--no-print-imm-hex` is used so FileCheck sees decimal immediates consistently.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/faddp-diagnostics.s`
Purpose: negative semantic checks for predicated floating pairwise add `faddp`. It enforces destination/source register identity, bans `.b`, rejects element-size mismatches, requires `/m` rather than `/z`, and restricts predicates to `p0..p7`. Integration role is operand-validation coverage for predicated floating reductions; risk is dependence on exact validator partitioning between “invalid element width” and “invalid operand.” Study note: the restricted-predicate check is a recurring SVE2 pattern for these predicated arithmetic forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/faddp.s`
Purpose: positive assembly/disassembly tests for `faddp` on `.h/.s/.d`, plus both predicated and unpredicated `movprfx` compatibility cases. Important configuration is the standard feature-gating matrix with explicit encoded bytes and unknown-disassembly checks. Integration role is to confirm opcode selection and MOVPRFX legality for pairwise FP ops; risk is brittleness to any change in textual formatting of predicates or prefixes. Study note: unlike some diagnostics files, this one demonstrates both legal `movprfx z31.d, p0/z, z6.d` and plain `movprfx z31, z6` prefixes before `faddp`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtlt-diagnostics.s`
Purpose: negative coverage for widening FP convert `fcvtlt`. It rejects all invalid width combinations, flags `/z` use here as requiring newer `sve2p2/sme2p2`, restricts predicates to `p0..p7`, and checks MOVPRFX incompatibility. Integration role is feature/operand discrimination around a conversion instruction that has nearby ISA variants; risk is that future feature aliasing could change the exact diagnostic from “invalid operand” to feature-specific rejection. Study note: the `/z` diagnostic is informative because it hints at a different ISA revision rather than a plain syntax error.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtlt.s`
Purpose: positive encoding tests for `fcvtlt` from half-to-single and single-to-double vector forms. The file verifies SVE2/SME acceptance, rejection without features, round-trip disassembly, and `<unknown>` without SVE2. Integration role is basic opcode coverage for widening FP conversion; risk is limited sample breadth because only two legal forms are encoded. Study note: the destination element size is the widened type (`z0.s` from `z1.h`, `z30.d` from `z31.s`).

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtnt-diagnostics.s`
Purpose: negative checks for narrowing FP convert `fcvtnt`. It distinguishes “invalid operand” from “invalid element width” for some bad width pairs, rejects `/z` as needing `sve2p2/sme2p2`, restricts predicates, and rejects following `movprfx`. Integration role is parser/semantic coverage for narrowing conversions, especially the diagnostic split around unsupported destination sizes. Risk is that validator normalization could collapse these errors and break exact FileCheck expectations. Study note: the file highlights that `z0.b` destinations fail differently from other width mismatches.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtnt.s`
Purpose: positive MC coverage for `fcvtnt` from `.s` to `.h` and `.d` to `.s`. Standard `RUN` lines enforce encode/decode, feature gating, and unknown-op fallback without SVE2. Integration role is opcode regression protection for narrowing convert-bottom/top family behavior; risk is sparse operand sampling. Study note: compare directly with `fcvtlt.s` to see top-vs-low/narrow-vs-wide opcode families.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtx-diagnostics.s`
Purpose: negative validation for `fcvtx`, enforcing only `.d -> .s` forms, banning `/z` except in newer ISA revisions, and restricting predicates. It does not include MOVPRFX negatives, focusing instead on width and predicate legality. Integration role is ensuring the assembler distinguishes `fcvtx` from related convert instructions and feature levels; risk is exact wording dependence on the `sve2p2/sme2p2` hint. Study note: all invalid-width cases use the same mnemonic, making this a compact specification of accepted operand shape.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtx.s`
Purpose: positive coverage for `fcvtx` encodings and legal MOVPRFX interactions. It tests two ordinary encodings and two prefixed sequences, under both `+sve2` and `+sme`, plus unknown disassembly without SVE2. Integration role is opcode locking for FP truncation/extract conversion and MOVPRFX compatibility; risk is that spacing/tab formatting in `CHECK-INST` is somewhat fragile. Study note: unlike the diagnostics file, this one proves both predicated and unpredicated `movprfx` are accepted before `fcvtx`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtxnt-diagnostics.s`
Purpose: negative tests for `fcvtxnt`, covering invalid widths, `/z` requiring newer ISA, restricted predicates, and illegal use after `movprfx`. Integration role is semantic validation for the narrowing “top” conversion form. Risk is repeated reliance on exact error text, especially around feature-level diagnostics. Study note: the bad cases mirror `fcvtx` but add MOVPRFX sequencing constraints.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtxnt.s`
Purpose: positive encoding/disassembly tests for `fcvtxnt` on `.s <- .d`. Important configuration is the standard SVE2/SME acceptance matrix and unknown fallback without SVE2. Integration role is narrow opcode coverage for this specific FP conversion family; risk is minimal operand variety. Study note: this file is intentionally tiny because the main complexity is in diagnostics and feature gating, not operand combinatorics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/flogb-diagnostics.s`
Purpose: negative tests for predicated floating `flogb`, rejecting `.b`, rejecting `/z` unless a newer ISA exists, and constraining restricted predicates. Integration role is validation of lane width and predicate mode for predicated unary FP ops. Risk is that if `flogb` feature gating evolves, the `/z` diagnostic could change. Study note: this file shows `flogb` is only meaningful for `.h/.s/.d`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/flogb.s`
Purpose: positive assembly/disassembly coverage for `flogb` on `.h/.s/.d`, plus legal prefixed `movprfx` sequences. It uses the usual encode/decode/gating matrix and confirms unknown disassembly without SVE2. Integration role is backend regression coverage for unary FP opcodes and MOVPRFX handling; risk is light lane/register coverage beyond all-`z31` and one prefixed `z4` case. Study note: the file demonstrates compatibility with both predicated and unpredicated prefixing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmaxnmp-diagnostics.s`
Purpose: negative semantic coverage for `fmaxnmp`, the NaN-minimizing pairwise max form. It checks destination/source matching, valid widths, equal element sizes, `/m` predicate mode, and restricted predicate range. Integration role is the validator side of FP pairwise-reduction instructions; risk is repetitive but fragile exact diagnostics. Study note: this file has the same structural rule set as `faddp-diagnostics.s`, just for a different FP opcode.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmaxnmp.s`
Purpose: positive tests for `fmaxnmp` encodings on `.h/.s/.d` plus legal `movprfx` pairings. Dependencies and integration role match the other predicated FP arithmetic tests: verify encode/decode, feature gating, and MOVPRFX acceptance. Risk is small sample size but adequate opcode-field coverage. Study note: the encoded bytes differ from `faddp` only in the opcode subfield, making these files useful for comparative backend study.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmaxp-diagnostics.s`
Purpose: negative tests for pairwise `fmaxp`, covering destination aliasing, element width mismatches, invalid predicate mode, and restricted predicate range. Integration role is semantic validation parity with related pairwise FP ops. Risk is mostly maintenance duplication across the family. Study note: use it to see which rules are shared across `faddp/fmaxp/fminp/...` and which are opcode-specific.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmaxp.s`
Purpose: positive encoding/disassembly coverage for `fmaxp` over `.h/.s/.d`, including both styles of legal `movprfx` prefix. Standard `RUN` lines enforce SVE2/SME acceptance and unknown fallback without SVE2. Integration role is regression coverage for the non-NaN-minimizing max pairwise form; risk is textual fragility in instruction rendering. Study note: compare with `fmaxnmp.s` to study how LLVM models closely related FP opcodes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fminnmp-diagnostics.s`
Purpose: negative coverage for `fminnmp`, mirroring the pairwise FP test pattern: destination/source identity, width legality, element-size agreement, predicate mode, and restricted predicate range. Integration role is operand-validation coverage for the NaN-minimizing min form. Risk is diagnostic brittleness due to shared validator code. Study note: the file is most useful as a consistency check against the `fmax*` and `fminp` families.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fminnmp.s`
Purpose: positive tests for `fminnmp` encodings and legal MOVPRFX combinations. It follows the standard `llvm-mc`/`llvm-objdump` matrix with SVE2/SME acceptance and unknown fallback. Integration role is backend opcode regression coverage. Study note: the prefixed cases intentionally use both predicated and plain `movprfx`, showing accepted sequencing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fminp-diagnostics.s`
Purpose: negative semantic checks for `fminp`, identical in shape to other pairwise FP diagnostics. It ensures source/dest aliasing, width agreement, proper `/m` predicate use, and restricted predicate range. Integration role is parser/validator coverage for the plain pairwise min instruction. Risk is duplication-heavy maintenance. Study note: the precise error classes here are a compact specification of the assembler’s operand matcher.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fminp.s`
Purpose: positive encode/decode coverage for `fminp` with legal `movprfx` usage. The file locks down representative encodings for `.h/.s/.d` and the fallback to `<unknown>` without SVE2. Integration role is standard MC regression protection for pairwise FP ops. Study note: together with `fminnmp.s`, it separates plain min from NaN-minimizing min behavior at the opcode-table level.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlalb-diagnostics.s`
Purpose: negative tests for `fmlalb`, covering indexed-lane register restrictions, lane bounds, invalid widths for both vector and indexed forms, and the ban on following predicated `movprfx`. Integration role is semantic validation for mixed vector/lane FP multiply-accumulate syntax. Risk is that index-validation diagnostics are very exact and sensitive to matcher ordering. Study note: `z7.h[n]` is the highest legal lane-source register here; `z8.h[0]` is rejected outright.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlalb.s`
Purpose: positive encoding tests for `fmlalb` in vector-vector and vector-lane forms, plus legal unpredicated `movprfx` cases. The file verifies SVE2/SME acceptance and `<unknown>` under `-sve2`. Integration role is opcode/reg-class coverage for lower-half FP multiply-accumulate long behavior. Study note: the examples exercise both full-vector and indexed-lane encodings, including the top legal lane index `7`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlalt-diagnostics.s`
Purpose: negative validation for `fmlalt`, structurally identical to `fmlalb-diagnostics.s` but for the top-half variant. It checks lane-source register range, lane bounds, width legality, and forbids use after predicated `movprfx`. Integration role is semantic regression protection for the sibling opcode. Study note: reading it beside `fmlalb-diagnostics.s` isolates only the opcode-family change; the operand rules are the same.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlalt.s`
Purpose: positive MC coverage for `fmlalt` encodings in vector and indexed-lane forms, with legal unpredicated `movprfx` prefixes. Dependencies and role match `fmlalb.s`: encode/decode, feature gating, and fallback disassembly checks. Risk is narrow data-point sampling but it spans both plain and indexed forms. Study note: the byte differences from `fmlalb.s` expose the backend’s top-vs-bottom sub-opcode field.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlslb-diagnostics.s`
Purpose: negative tests for `fmlslb`, the subtracting counterpart to `fmlalb`. It validates lane source range, lane bounds, width legality, and MOVPRFX hazard handling. Integration role is matcher/validator coverage for lane-form fused multiply-subtract long. Study note: the diagnostics are intentionally parallel to the `fmlal*` family, which helps spot inconsistencies in backend operand constraints.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlslb.s`
Purpose: positive encoding coverage for `fmlslb` vector and lane forms, plus legal unpredicated `movprfx` sequences. It verifies SVE2/SME acceptance and unknown fallback without SVE2. Integration role is opcode regression coverage for lower-half subtract-long fused multiply. Study note: the examples mirror `fmlalb.s` almost exactly except for opcode bytes, which is useful for comparative study.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlslt-diagnostics.s`
Purpose: negative semantic validation for `fmlslt`, checking restricted lane-source register ranges, lane bounds, invalid widths, and illegal predicated `movprfx` sequencing. Integration role is validator coverage for the top-half subtract-long fused multiply variant. Risk is identical to the other indexed-lane FP multiply-accumulate tests: exact error-text coupling. Study note: this is the “top” counterpart to `fmlslb`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlslt.s`
Purpose: positive encode/decode tests for `fmlslt`, including vector-vector, lane-indexed, and legal unpredicated `movprfx` combinations. Standard SVE2/SME gating and unknown-fallback checks apply. Integration role is backend coverage for top-half fused multiply-subtract-long encoding. Study note: the `z7.h[7]` case verifies the upper lane boundary in a legal encoding.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f16f32mm-diagnostics.s`
Purpose: negative tests for matrix multiply-accumulate `fmmla` under `+sve-f16f32mm`. It distinguishes wrong element-size families: `.b` forms complain about requiring `f8f32mm`, `.d` results are invalid width, and mixed `.h/.s` pairs are invalid width. Integration role is feature discrimination between multiple FMMLA ISA extensions. Study note: this file is valuable because it shows LLVM’s matcher prefers alternate-feature diagnostics when another FMMLA flavor exists.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f16f32mm.s`
Purpose: positive tests for `fmmla z*.s, z*.h, z*.h` under `+sve,+sve-f16f32mm`, including re-disassembly/re-encoding verification. Important config includes the extra round-trip pipeline through `sed` and `llvm-mc -disassemble -show-encoding`, which hardens textual and binary stability. Integration role is specialized feature-gating and encoding coverage for the FP16->FP32 matrix multiply extension. Risk is dependence on external `sed` behavior and exact disassembly formatting. Study note: the file also includes an initial `movprfx`, but unlike many other tests it is only checked as part of the instruction stream, not as a legality edge case.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f8f16mm-diagnostics.s`
Purpose: negative coverage for the FP8->FP16 `fmmla` flavor under `+sve2,+f8f16mm`. It rejects bad destination widths, redirects `.s/.h/.h` forms toward `sve-f16f32mm`, and `.s/.s/.s` toward `f32mm`. Integration role is ensuring the instruction matcher routes unsupported operand shapes to the correct extension diagnostics. Study note: this file demonstrates how one mnemonic fans out across multiple extension families.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f8f16mm.s`
Purpose: positive encoding and disassembly coverage for `fmmla z*.h, z*.b, z*.b` under `+sve2,+f8f16mm`, with re-encoding round-trip validation. Integration role is specialized opcode coverage for FP8->FP16 matrix multiply. Risk is that multiple FMMLA variants make feature diagnostics easy to destabilize. Study note: the required feature error is explicitly `f8f16mm sve2`, not plain SVE2.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f8f32mm-diagnostics.s`
Purpose: negative coverage for the FP8->FP32 `fmmla` flavor under `+sve2,+f8f32mm`. It rejects bad widths and uses alternate-feature diagnostics to point `.h` destinations to `f8f16mm`, `.h` sources to `sve-f16f32mm`, and `.s/.s/.s` to `f32mm`. Integration role is extension-selection validation across overlapping FMMLA mnemonics. Study note: this is a compact map of the FMMLA feature matrix.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f8f32mm.s`
Purpose: positive encode/decode and re-encoding tests for `fmmla z*.s, z*.b, z*.b` under `+sve2,+f8f32mm`. Dependencies include `llvm-mc`, `llvm-objdump`, `FileCheck`, and the extra disassemble pass. Integration role is binary-format stability for the FP8->FP32 matrix multiply extension. Study note: required feature diagnostics say `f8f32mm sve2`, which distinguishes it from the other FMMLA families.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/histcnt-diagnostics.s`
Purpose: negative tests for `histcnt`, rejecting `.b/.h`, enforcing `/z` rather than `/m`, restricting predicates, and forbidding post-`movprfx` use. Integration role is validator coverage for histogram-count instructions, which are SVE2-only rather than SVE2/SME shared. Study note: the two MOVPRFX negatives make explicit that both predicated and plain prefixes are illegal here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/histcnt.s`
Purpose: positive coverage for `histcnt` on `.s/.d`, with explicit rejection both without SVE2 and with `+sme` alone. That extra `RUN` line matters: unlike many files in this subset, the instruction is not accepted as an SME alias. Integration role is feature-matrix regression coverage, not just encoding. Study note: this file is a good example of a test distinguishing SVE2-only from SVE2-or-SME instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/histseg-diagnostics.s`
Purpose: negative tests for `histseg`, rejecting anything but byte elements and banning use after either plain or predicated `movprfx`. Integration role is validator coverage for another histogram instruction with simple operand syntax but strict width rules. Risk is mainly exact error-text stability. Study note: both `movprfx z31, z6` and `movprfx z31.b, p0/m, z6.b` are treated as making the following instruction unpredictable.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/histseg.s`
Purpose: positive encode/decode coverage for byte-only `histseg`, with explicit failure without SVE2 and with SME alone. Integration role is SVE2-only feature gating and encoding regression. Study note: only one legal example is needed because the operand form is simple and width space is tiny.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1b-diagnostics.s`
Purpose: negative tests for non-temporal byte load `ldnt1b`, covering invalid result widths, invalid base-vector element sizes, illegal vector offsets, wrong predicate mode, restricted predicate range, malformed vector lists, and MOVPRFX incompatibility. Integration role is parser/validator coverage for complex gather-load syntax. Study note: the file shows both shorthand and braced destination spellings are accepted elsewhere, so these negatives focus on operand semantics rather than syntax form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1b.s`
Purpose: positive coverage for `ldnt1b` in both shorthand (`ldnt1b z0.s, ...`) and explicit-list (`ldnt1b { z0.s }, ...`) spellings, with optional scalar offset `x0/xzr` and `.s/.d` destination widths. Integration role is broad syntax/encoding coverage for non-temporal gather loads plus SVE2-only gating. Risk is text-rendering sensitivity because objdump canonicalizes some `xzr` forms away. Study note: `CHECK-INST` proves LLVM accepts both source spellings but disassembles canonically with braces.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1d-diagnostics.s`
Purpose: negative tests for non-temporal doubleword load `ldnt1d`. It rejects illegal destination widths, bad base-vector widths, vector offset operands, `/m` predicate mode, out-of-range restricted predicates, malformed vector lists, and use after `movprfx`. Integration role is semantic validation for the simplest of the `ldnt1*` family. Study note: result type is only `{ z*.d }`, unlike the widening sign-extending forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1d.s`
Purpose: positive tests for `ldnt1d` with and without explicit braces, and with omitted vs explicit `x0/xzr` offsets. Standard SVE2-only gating and unknown fallback are enforced. Integration role is opcode and syntax coverage for the non-temporal 64-bit gather load. Study note: as with `ldnt1b.s`, objdump normalizes the no-offset `xzr` case to `[z31.d]`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1h-diagnostics.s`
Purpose: negative validation for non-temporal halfword load `ldnt1h`, including illegal result widths, invalid base-vector element widths, bad offsets, predicate misuse, vector-list shape errors, and MOVPRFX hazards. Integration role is operand-shape coverage for widening/non-widening load spellings. Study note: the accepted result types are `.s` and `.d`, not `.h`, which is the key semantic rule being protected.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1h.s`
Purpose: positive coverage for `ldnt1h` in shorthand and braced forms, targeting `.s` and `.d` destinations and optional scalar offsets. Integration role is encode/decode regression protection for the non-temporal halfword-load family. Study note: this mirrors `ldnt1b.s` structurally, letting you compare how element-width bits move across the opcode.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sb-diagnostics.s`
Purpose: negative tests for sign-extending byte non-temporal load `ldnt1sb`, exercising invalid result widths, bad base-vector widths, invalid offsets, predicate mode/range errors, bad vector lists, and MOVPRFX incompatibility. Integration role is semantic validation for signed-extending gather loads. Study note: `.s` and `.d` destinations are the legal widened forms being implicitly specified.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sb.s`
Purpose: positive coverage for `ldnt1sb` shorthand and braced syntaxes, with optional scalar offset and `.s/.d` widened results. Integration role is encoding/disassembly protection for sign-extending byte loads plus SVE2-only gating. Study note: compare bytes here with `ldnt1b.s` to see where sign-extension changes the opcode field.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sh-diagnostics.s`
Purpose: negative validation for sign-extending halfword non-temporal loads `ldnt1sh`. It covers illegal result widths, bad base-vector widths, invalid offset types, wrong predicate mode/range, invalid vector lists, and MOVPRFX hazards. Integration role is gather-load semantic coverage. Study note: it closely parallels `ldnt1sb-diagnostics.s` but for halfword sources.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sh.s`
Purpose: positive encode/decode tests for `ldnt1sh` in both accepted destination spellings, with `.s/.d` widening and optional `x0/xzr` offsets. Integration role is opcode and syntax regression coverage for sign-extending halfword loads. Study note: canonical disassembly again normalizes some offset spelling choices.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sw-diagnostics.s`
Purpose: negative tests for sign-extending word non-temporal load `ldnt1sw`, rejecting all non-`.d` result types, bad base widths, vector offsets, invalid predicate usage, malformed vector lists, and use after `movprfx`. Integration role is validator coverage for the final signed-widening member of the `ldnt1*` family. Study note: because only `.d` results are legal, the diagnostics are slightly narrower than the byte/halfword variants.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sw.s`
Purpose: positive shorthand/braced coverage for `ldnt1sw { z*.d }`, with omitted or explicit scalar offsets. Integration role is encoding and feature-gating regression coverage for the sign-extending word load. Study note: it is the simplest signed-widening non-temporal load because only one destination width exists.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1w-diagnostics.s`
Purpose: negative tests for zero-extending/non-widening word non-temporal load `ldnt1w`, covering illegal result widths, bad base widths, invalid offsets, wrong predicate mode/range, bad vector lists, and MOVPRFX incompatibility. Integration role is parser/validator coverage for another gather-load form. Study note: legal destinations are `.s` and `.d`, unlike `ldnt1sw` where only `.d` is allowed.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1w.s`
Purpose: positive encode/decode coverage for `ldnt1w` in shorthand and braced spellings with `.s/.d` destinations and optional scalar offsets. Integration role is full syntax coverage for the non-temporal word-load family, with SVE2-only gating. Study note: the file is a near-template sibling of `ldnt1h.s` and `ldnt1b.s`, useful for comparing opcode layout.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/match-diagnostics.s`
Purpose: negative validation for predicate-producing `match`, covering restricted predicate source range, `/z` vs `/m` mode, valid destination predicate class, invalid element widths, and MOVPRFX incompatibility. Integration role is matcher coverage for instructions that write predicate registers rather than Z registers. Study note: destination predicates must be `.b` or `.h`; `.s/.d` predicate destinations are explicitly rejected.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/match.s`
Purpose: positive MC coverage for `match` on byte and halfword forms with varying predicate and Z-register operands. The standard SVE2-only gating and unknown fallback apply. Integration role is encoding/disassembly regression coverage for predicate-generating comparisons. Study note: the examples show that the destination predicate can be high-numbered (`p15`) while the governing restricted predicate is still limited to `p0..p7`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/mla-diagnostics.s`
Purpose: negative tests for indexed `mla`, covering restricted lane-source register ranges (`z0..z7` or `z0..z15` depending on width), lane bounds, and predicated MOVPRFX incompatibility. Integration role is semantic coverage for lane-indexed integer multiply-accumulate. Study note: the diagnostics expose a width-dependent restricted-register rule that differs from the generic “invalid operand” style used elsewhere.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/mla.s`
Purpose: positive encoding/disassembly coverage for `mla` lane forms on `.h/.s/.d`, plus legal plain `movprfx` prefixing. Integration role is opcode coverage for lane-indexed multiply-accumulate. Study note: only indexed forms are tested here; this file documents the legal max lane indices `7`, `3`, and `1` for `h/s/d`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/mls-diagnostics.s`
Purpose: negative tests for indexed `mls`, matching `mla-diagnostics.s` but for subtract-accumulate. It validates restricted source register ranges, lane bounds, and the ban on following predicated `movprfx`. Integration role is validator symmetry for the lane-indexed arithmetic family. Study note: the diagnostic wording is identical to `mla`, which is useful when checking consistency.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/mls.s`
Purpose: positive encoding tests for indexed `mls` on `.h/.s/.d`, with legal plain `movprfx` prefixing. Integration role is backend regression coverage for lane-indexed multiply-subtract. Study note: compare encodings against `mla.s`; the lane rules are identical and only the opcode field changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/mul-diagnostics.s`
Purpose: negative coverage for both vector-vector and lane-indexed `mul`. It checks restricted source-register ranges for indexed forms, lane bounds, invalid widths across scalar and indexed variants, and MOVPRFX hazards for both plain and indexed encodings. Integration role is broad operand-validation coverage for one of the more overloaded arithmetic mnemonics. Study note: this file is especially useful because it shows `.b` is allowed for vector-vector `mul` but not for indexed-lane `mul`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/mul.s`
Purpose: positive tests for `mul` in full-vector `.b/.h/.s/.d` forms and indexed `.h/.s/.d` forms. Standard SVE2/SME gating, unknown fallback, and explicit bytes are used. Integration role is comprehensive opcode coverage across both syntax families. Study note: this file is one of the few that covers both plain triadic and indexed-lane encodings for the same mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/nbsl-diagnostics.s`
Purpose: negative tests for `nbsl`, enforcing equal element widths across all operands, destination/source identity on the first two operands, and rejecting predicated `movprfx` before the instruction. Integration role is semantic validation for a four-operand bitwise select-like instruction. Study note: the first source operand must exactly alias the destination, which is the key non-obvious rule.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/nbsl.s`
Purpose: positive encoding/disassembly coverage for `nbsl`, including a legal plain `movprfx` case. Integration role is opcode regression coverage for this four-Z-register logical instruction. Study note: unlike many files, only `.d` form is shown, implying the main concern here is opcode behavior rather than width matrix breadth.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/nmatch-diagnostics.s`
Purpose: negative validator coverage for `nmatch`, mirroring `match-diagnostics.s`: restricted governing predicate range, `/z` requirement, valid destination predicate class, valid element widths, and MOVPRFX incompatibility. Integration role is ensuring the assembler distinguishes `nmatch`’s predicate result rules from generic predicate ops. Study note: the rule set is the same as `match`; only the opcode family changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/nmatch.s`
Purpose: positive encode/decode coverage for `nmatch` on byte and halfword forms. It verifies SVE2-only gating and unknown fallback without SVE2. Integration role is binary regression protection for the negative-match predicate instruction. Study note: as with `match.s`, the governing predicate is restricted while destination predicate numbering is not.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmul-diagnostics.s`
Purpose: negative tests for `pmul`, rejecting non-byte widths and forbidding use after either predicated or plain `movprfx`. Integration role is narrow validator coverage for polynomial multiply. Study note: this file shows `pmul` is byte-only in this form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmul.s`
Purpose: positive assembly/disassembly coverage for byte-only `pmul`, with representative low and high register numbers. Integration role is opcode regression coverage for SVE2/SME polynomial multiply. Study note: the absence of lane or width variants makes this one of the simplest positive instruction files in the set.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullb-128-diagnostics.s`
Purpose: negative validation for the 128-bit AES-related `pmullb` form under `+sve2-aes`, mainly rejecting `.q` misuse and MOVPRFX hazards. Integration role is validator coverage for the SVE AES extension rather than plain SVE2 integer widening multiply. Study note: feature context is crucial here; the instruction requires AES-related vector crypto support, not the generic `pmullb` family rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullb-128.s`
Purpose: positive encode/decode coverage for `pmullb z*.q, z*.d, z*.d` under alternate feature spellings (`+sve2-aes`, `+sve2,+sve-aes`, `+ssve-aes,+sve-aes`). Integration role is especially important for feature-alias handling, proving multiple attribute combinations map to the same instruction availability. Study note: the required-feature diagnostic is phrased as `sve or ssve-aes sve-aes`, exposing LLVM’s feature-composition model.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullb-diagnostics.s`
Purpose: negative tests for generic `pmullb`, rejecting all invalid width pairings and forbidding execution after `movprfx`. Integration role is validator coverage for widening polynomial multiply bottom-half. Study note: `.q` is rejected as “invalid operand” rather than “invalid element width,” which hints at a distinct operand-class path in the matcher.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullb.s`
Purpose: positive encoding tests for generic `pmullb` widening from `.b -> .h` and `.s -> .d`. Standard SVE2/SME gating and unknown fallback apply. Integration role is opcode regression coverage for the non-AES widening polynomial multiply family. Study note: compare with `pmullb-128.s`; same mnemonic, different operand classes and feature requirements.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullt-128-diagnostics.s`
Purpose: negative validation for the AES-related 128-bit `pmullt` form under `+sve2-aes`, rejecting invalid `.q` width usage and MOVPRFX hazards. Integration role mirrors the `pmullb-128` diagnostics but for the top-half variant. Study note: the file is mostly about feature-scoped legality rather than rich operand-space checking.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullt-128.s`
Purpose: positive encode/decode coverage for `pmullt z*.q, z*.d, z*.d` across alternate AES feature spellings. Integration role is feature-alias regression coverage for the top-half 128-bit polynomial multiply. Study note: compare its bytes with `pmullb-128.s` to isolate the top-vs-bottom opcode delta.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullt-diagnostics.s`
Purpose: negative tests for generic `pmullt`, rejecting invalid widths and use after `movprfx`. Integration role is validator coverage for the top-half widening polynomial multiply. Study note: structure is identical to `pmullb-diagnostics.s`, confirming shared operand rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullt.s`
Purpose: positive coverage for generic `pmullt` widening byte->halfword and word->doubleword forms. It uses the usual SVE2/SME gating and unknown fallback matrix. Integration role is opcode regression coverage for the top-half sibling of `pmullb`. Study note: the file’s small size reflects that width legality is the main semantic dimension.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/raddhnb-diagnostics.s`
Purpose: negative tests for `raddhnb`, rejecting same-width operands instead of widened/narrowed pairs and forbidding following `movprfx`. Integration role is validator coverage for rounding add-narrow-bottom instructions. Study note: all legal forms narrow from a wider source element size to a smaller destination size; the bad cases make that pattern explicit.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/raddhnb.s`
Purpose: positive encoding coverage for `raddhnb` across `h->b`, `s->h`, and `d->s` source/destination width pairs. Standard SVE2/SME gating and unknown fallback are used. Integration role is backend regression coverage for bottom-half rounding add-narrow. Study note: the three examples fully encode the allowed width ladder.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/raddhnt-diagnostics.s`
Purpose: negative validation for `raddhnt`, mirroring `raddhnb-diagnostics.s` but for the top-half result form. Integration role is semantic coverage for rounding add-narrow-top. Study note: the only substantive distinction from the `b` file is the opcode family; operand rules are shared.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/raddhnt.s`
Purpose: positive encode/decode coverage for `raddhnt` over the same legal width ladder as `raddhnb.s`. Integration role is opcode regression coverage for the top-half narrowing form. Study note: compare encodings with `raddhnb.s` to see how LLVM separates bottom/top forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rax1-diagnostics.s`
Purpose: negative tests for SHA3-related `rax1` under `+sve2-sha3`, rejecting non-`.d` widths and use after `movprfx`. Integration role is validator coverage for crypto instructions that are not part of plain SVE2 integer arithmetic. Study note: the feature context is important; the `RUN` line targets `sve2-sha3`, not generic SVE2.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rax1.s`
Purpose: positive encode/decode coverage for `rax1 z*.d, z*.d, z*.d` under several equivalent feature combinations (`+sve2-sha3`, `+sve,+sve-sha3`, `+sme2p1,+sve-sha3`). Integration role is feature-alias regression coverage for SHA3 support and its SVE/SME2p1 interactions. Study note: the required-feature diagnostic is phrased as `sve or sme2p1 sve-sha3`, which is more complex than plain SVE2 tests.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rshrnb-diagnostics.s`
Purpose: negative tests for `rshrnb`, covering immediate ranges that depend on source width, rejecting invalid same-width forms, and banning post-`movprfx` execution. Integration role is operand/immediate validator coverage for rounding shift-right narrow bottom instructions. Study note: the immediate ranges `[1,8]`, `[1,16]`, `[1,32]` are the compact semantic core of the instruction family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rshrnb.s`
Purpose: positive encode/decode coverage for `rshrnb` across all legal width ladders and edge immediates. `--no-print-imm-hex` ensures stable decimal rendering for FileCheck. Integration role is binary regression coverage for bottom-half rounding shift-right narrow. Study note: the highest legal immediates (`8/16/32`) are encoded explicitly, which is valuable for boundary testing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rshrnt-diagnostics.s`
Purpose: negative validation for `rshrnt`, identical in structure to `rshrnb-diagnostics.s` but for the top-half form. Integration role is immediate-range and width validation for the sibling opcode. Study note: the only semantic difference from `rshrnb` is which half of the result is targeted; operand legality is the same.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rshrnt.s`
Purpose: positive coverage for `rshrnt` on all legal width ladders with boundary immediates. Integration role is encoding/disassembly regression coverage for the top-half rounding shift-right narrow form. Study note: comparing byte encodings with `rshrnb.s` is useful for locating the opcode-bit distinction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rsubhnb-diagnostics.s`
Purpose: negative tests for `rsubhnb`, rejecting illegal same-width operands and forbidding use after either plain or predicated `movprfx`. Integration role is validator coverage for rounding subtract-narrow-bottom. Study note: this family follows the same width ladder as `raddhnb`, just with subtraction semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rsubhnb.s`
Purpose: positive encoding coverage for `rsubhnb` on legal widened-source/narrowed-destination pairs. Standard SVE2/SME gating and unknown fallback apply. Integration role is opcode regression coverage for bottom-half rounding subtract narrow. Study note: the operand progression `h->b`, `s->h`, `d->s` again defines the family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rsubhnt-diagnostics.s`
Purpose: negative semantic validation for `rsubhnt`, mirroring `rsubhnb-diagnostics.s`. Integration role is validator coverage for the top-half subtract-narrow form. Study note: as with the add family, the diagnostic file mostly exists to pin matcher behavior rather than document new operand rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rsubhnt.s`
Purpose: positive encode/decode tests for `rsubhnt` across the three legal width pairs. Integration role is backend regression coverage for top-half rounding subtract narrow. Study note: this file, together with `rsubhnb.s`, defines the two opcode branches of the rounding subtract-narrow family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saba-diagnostics.s`
Purpose: negative tests for `saba`, rejecting mixed element widths and banning use after predicated `movprfx`. Integration role is validator coverage for signed absolute-difference accumulate. Study note: unlike many files, only one invalid-width case is needed because the legal pattern is simply “all widths match.”

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saba.s`
Purpose: positive coverage for `saba` over `.b/.h/.s/.d`, plus a legal plain `movprfx` case. Integration role is standard opcode and feature-gating regression coverage for signed absolute-difference accumulate. Study note: the family is shared by SVE2 and SME, as shown by the `RUN` matrix.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabalb-diagnostics.s`
Purpose: negative tests for `sabalb`, rejecting same-width forms rather than widened accumulations and banning use after predicated `movprfx`. Integration role is validator coverage for signed absolute-difference accumulate long, bottom-half. Study note: the legal result width is always one step wider than the inputs.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabalb.s`
Purpose: positive encode/decode coverage for `sabalb` across `.b->h`, `.h->s`, and `.s->d`, including a legal plain `movprfx` case. Integration role is opcode regression coverage for bottom-half signed abs-diff accumulate long. Study note: this file is a good template for the many widen-accumulate families in SVE2.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabalt-diagnostics.s`
Purpose: negative validation for `sabalt`, structurally identical to `sabalb-diagnostics.s` but for the top-half variant. Integration role is semantic coverage for the sibling opcode. Study note: bottom/top differences are encoded, not semantic, so diagnostics are shared.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabalt.s`
Purpose: positive encoding coverage for `sabalt` on all three legal width ladders, plus a legal plain `movprfx` prefix. Integration role is backend regression protection for top-half signed abs-diff accumulate long. Study note: compare with `sabalb.s` to see only the sub-opcode difference.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabdlb-diagnostics.s`
Purpose: negative tests for `sabdlb`, rejecting same-width forms and use after `movprfx`. Integration role is validator coverage for signed absolute-difference long, bottom-half, without accumulation. Study note: this is the non-accumulating counterpart to `sabalb`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabdlb.s`
Purpose: positive coverage for `sabdlb` across legal widening width pairs. Standard SVE2/SME gating and unknown fallback are used. Integration role is opcode regression coverage for bottom-half signed abs-diff long. Study note: `z31.d, z31.s, z31.s` is the widest legal form shown.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabdlt-diagnostics.s`
Purpose: negative semantic coverage for `sabdlt`, mirroring `sabdlb-diagnostics.s`. Integration role is validator parity for the top-half form. Study note: it exists mainly to pin separate matcher tables for `b` and `t` variants.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabdlt.s`
Purpose: positive encoding/disassembly tests for `sabdlt` over the legal widening width ladder. Integration role is regression coverage for the top-half signed abs-diff long encoding. Study note: together with `sabdlb.s`, it captures the full family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sadalp-diagnostics.s`
Purpose: negative tests for predicated `sadalp`, ensuring the source is narrower than the destination, restricting predicates to `p0..p7`, and checking a special MOVPRFX hazard when the prefix element size differs from the instruction’s source size. Integration role is nuanced validator coverage for pairwise widening accumulate under predication. Study note: the last diagnostic is more specific than generic MOVPRFX errors and exposes element-size-sensitive unpredictability rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sadalp.s`
Purpose: positive coverage for `sadalp` on `.b->h`, `.h->s`, and `.s->d`, plus legal predicated and plain `movprfx` cases. Integration role is opcode and MOVPRFX compatibility regression coverage for signed pairwise add-accumulate long. Study note: this is one of the few files where the prefix compatibility depends on matching the destination element size, as highlighted by the diagnostics companion.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlb-diagnostics.s`
Purpose: negative tests for `saddlb`, rejecting same-width inputs and use after `movprfx`. Integration role is validator coverage for signed add-long bottom-half. Study note: the file is intentionally minimal because the width ladder is the core rule.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlb.s`
Purpose: positive encode/decode coverage for `saddlb` over the legal widen pairs `.b->h`, `.h->s`, `.s->d`. Integration role is opcode regression coverage for bottom-half signed add-long. Study note: this is a canonical example of SVE2 “long” arithmetic family testing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlbt-diagnostics.s`
Purpose: negative validation for `saddlbt`, rejecting invalid same-width forms and post-`movprfx` use. Integration role is semantic coverage for the bottom/top mixed add-long variant. Study note: the `bt` mnemonic indicates a lower destination accumulation with upper-half source selection, and the tests focus on width legality rather than documenting that behavior directly.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlbt.s`
Purpose: positive coverage for `saddlbt` across the three legal width ladders. Standard SVE2/SME gating and unknown fallback apply. Integration role is backend regression coverage for this mixed-half add-long opcode. Study note: compare against `saddlb.s` and `saddlt.s` to understand LLVM’s naming-to-opcode mapping.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlt-diagnostics.s`
Purpose: negative tests for `saddlt`, rejecting illegal same-width forms and use after `movprfx`. Integration role is validator coverage for signed add-long top-half. Study note: rules are shared with `saddlb`, differing only in which input half is consumed.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlt.s`
Purpose: positive encode/decode coverage for `saddlt` over legal widening pairs. Integration role is regression coverage for top-half signed add-long. Study note: byte comparisons with `saddlb.s` isolate the top/bottom opcode distinction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddwb-diagnostics.s`
Purpose: negative validation for `saddwb`, rejecting invalid same-width forms and post-`movprfx` use. Integration role is semantic coverage for signed add wide bottom-half, where destination and first source are wide and second source is narrow. Study note: this family is “wide” rather than “long,” so the destination width matches the accumulator, not a newly widened result.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddwb.s`
Purpose: positive coverage for `saddwb` on `.h/.s/.d` destinations with narrower second operands. Integration role is backend regression protection for signed add-wide bottom. Study note: the operand pattern `zD.wide, zN.wide, zM.narrow` is the key semantic rule encoded by the examples.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddwt-diagnostics.s`
Purpose: negative tests for `saddwt`, rejecting illegal same-width forms and use after `movprfx`. Integration role is validator coverage for the top-half add-wide variant. Study note: as elsewhere, bottom/top semantics share the same width legality.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddwt.s`
Purpose: positive encode/decode coverage for `saddwt` across `.h/.s/.d` destinations with narrower second operands. Integration role is opcode regression coverage for signed add-wide top. Study note: compare with `saddwb.s` to isolate bottom/top opcode selection.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sbclb-diagnostics.s`
Purpose: negative tests for `sbclb`, rejecting unsupported narrow widths and forbidding use after predicated `movprfx`. Integration role is validator coverage for subtract-with-carry long/bottom forms. Study note: only `.s` and `.d` are legal, which the diagnostics imply by rejecting `.b/.h`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sbclb.s`
Purpose: positive coverage for `sbclb` on `.s` and `.d`, plus legal plain `movprfx` prefixing. Integration role is opcode regression coverage for subtract-with-carry lower-half behavior. Study note: the file is deliberately narrow because the family only exists for wider element sizes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sbclt-diagnostics.s`
Purpose: negative validation for `sbclt`, mirroring `sbclb-diagnostics.s`. Integration role is semantic coverage for the top-half subtract-with-carry variant. Study note: the only explicit illegal widths are `.b` and `.h`, reinforcing that legal forms start at `.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sbclt.s`
Purpose: positive encode/decode coverage for `sbclt` on `.s` and `.d`, with a legal plain `movprfx` case. Integration role is opcode regression protection for the top-half subtract-with-carry form. Study note: compare bytes with `sbclb.s` for the expected sub-opcode shift.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shadd-diagnostics.s`
Purpose: negative tests for predicated `shadd`, enforcing destination/source aliasing, equal element sizes, `/m` predicate mode, and restricted predicate range. Integration role is semantic coverage for signed halving add. Study note: these predicated arithmetic files form a consistent mini-framework inside the SVE2 MC tests.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shadd.s`
Purpose: positive coverage for `shadd` across `.b/.h/.s/.d`, plus legal predicated and plain `movprfx` cases. Integration role is opcode regression and MOVPRFX compatibility coverage for signed halving add. Study note: the two prefixed cases show that `shadd` permits both prefix forms when the destination matches.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shrnb-diagnostics.s`
Purpose: negative tests for `shrnb`, covering width-dependent immediate ranges, invalid same-width forms, and MOVPRFX hazards. Integration role is validator coverage for shift-right narrow bottom without rounding. Study note: immediate ranges are the same as `rshrnb` but without the rounding semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shrnb.s`
Purpose: positive encode/decode coverage for `shrnb` across legal width pairs and boundary immediates. Integration role is opcode regression protection for non-rounding shift-right narrow bottom. Study note: `--no-print-imm-hex` is again used to stabilize immediate formatting in checks.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shrnt-diagnostics.s`
Purpose: negative validation for `shrnt`, mirroring `shrnb-diagnostics.s` for the top-half result form. Integration role is immediate-range and width coverage for the sibling opcode. Study note: compare with `rshrnt-diagnostics.s` to separate rounding vs non-rounding families.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shrnt.s`
Purpose: positive coverage for `shrnt` over all legal width pairs and edge immediates. Integration role is backend regression coverage for non-rounding shift-right narrow top. Study note: paired with `shrnb.s`, it captures the full non-rounding narrow-shift family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shsub-diagnostics.s`
Purpose: negative tests for predicated `shsub`, enforcing destination/source aliasing, equal widths, `/m` predicate use, and restricted predicate range. Integration role is validator coverage for signed halving subtract. Study note: structure is identical to `shadd-diagnostics.s`, confirming shared operand rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shsub.s`
Purpose: positive encode/decode coverage for `shsub` across `.b/.h/.s/.d`, including legal predicated and plain `movprfx` cases. Integration role is opcode regression and MOVPRFX compatibility coverage for signed halving subtract. Study note: the prefixed cases parallel `shadd.s`, useful for checking family consistency.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shsubr-diagnostics.s`
Purpose: negative tests for predicated `shsubr`, covering the same aliasing, width, predicate-mode, and restricted-predicate rules as `shsub`. Integration role is semantic coverage for reversed signed halving subtract. Study note: the operand rules are identical; only result semantics/opcode differ.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/shsubr.s`
Purpose: positive coverage for `shsubr` across `.b/.h/.s/.d`, with legal predicated and plain `movprfx` sequences. Integration role is opcode regression coverage for reversed halving subtract. Study note: compare bytes against `shsub.s` to see how LLVM distinguishes reversed arithmetic variants.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sli-diagnostics.s`
Purpose: negative tests for `sli`, checking width-dependent immediate ranges, rejecting mismatched element sizes, and forbidding use after `movprfx`. Integration role is immediate/operand validation for shift-left insert. Study note: legal immediates are zero-based here (`[0,7]`, `[0,15]`, `[0,31]`, `[0,63]`), unlike the narrow-shift families that start at `1`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sli.s`
Purpose: positive encode/decode coverage for `sli` across all element widths with both minimum and maximum immediates. Integration role is opcode and immediate-field regression protection for shift-left insert. Study note: this file is a compact map of the immediate bit-width per element size.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sm4e-diagnostics.s`
Purpose: negative tests for SM4 encryption round `sm4e` under `+sve2-sm4`, enforcing destination/source aliasing, `.s`-only widths, and MOVPRFX incompatibility. Integration role is validator coverage for SVE crypto instructions with stricter operand semantics. Study note: the file makes it clear `sm4e` is state-transforming in-place because operand 1 must match the destination.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sm4e.s`
Purpose: positive encode/decode coverage for `sm4e z*.s, z*.s, z*.s` under `+sve2-sm4`, with rejection without SM4 support or with plain SME. Integration role is feature-gating regression coverage for SVE SM4 crypto support. Study note: the required-feature diagnostic uses `sve-sm4`, not generic SVE2.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sm4ekey-diagnostics.s`
Purpose: negative validation for `sm4ekey`, rejecting non-`.s` widths and disallowing both predicated and plain `movprfx` before the instruction. Integration role is semantic coverage for the SM4 key schedule instruction. Study note: unlike `sm4e`, there is no destination/source aliasing rule in the diagnostics, so the interesting constraints are width and prefix legality.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sm4ekey.s`
Purpose: positive coverage for `sm4ekey z*.s, z*.s, z*.s` under `+sve2-sm4`, with SVE2-only unknown fallback checks. Integration role is opcode regression coverage for the SM4 key expansion/vector-key instruction. Study note: required feature text again names `sve-sm4`, reinforcing the crypto-extension dependency.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smaxp-diagnostics.s`
Purpose: negative tests for predicated `smaxp`, enforcing destination/source aliasing, equal widths, `/m` predicate use, and restricted predicate range. Integration role is semantic coverage for signed pairwise max. Study note: this is the integer analogue of the `fmaxp` family, with the same predicate structure.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smaxp.s`
Purpose: positive encode/decode coverage for `smaxp` across `.b/.h/.s/.d`, plus legal predicated and plain `movprfx` combinations. Integration role is opcode and prefix-compatibility regression protection for signed pairwise max. Study note: the prefixed examples are chosen to exercise both the lowest and highest restricted predicate cases.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sminp-diagnostics.s`
Purpose: negative validation for predicated `sminp`, with the same aliasing, width, predicate-mode, and restricted-predicate rules as `smaxp`. Integration role is semantic coverage for signed pairwise min. Study note: it is structurally identical to `smaxp-diagnostics.s`, which helps reveal any backend inconsistency.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sminp.s`
Purpose: positive coverage for `sminp` across `.b/.h/.s/.d`, including legal MOVPRFX interactions. Integration role is backend regression protection for signed pairwise min encoding and disassembly. Study note: together with `smaxp.s`, it completes the integer pairwise min/max family in this subset.
