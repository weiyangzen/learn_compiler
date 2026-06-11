## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcpy-diagnostics.s`
- Negative MC test for `fcpy` diagnostics under `llvm-mc -mattr=+sve`; validates parser/operand checking rather than encoding.
- Covers two failure classes: invalid predicate suffix (`p0/z` is rejected for this form) and out-of-domain FP immediates for `.h/.s/.d` predicated copies. `FileCheck` asserts exact error text such as `invalid operand for instruction` and `expected compatible register or floating-point constant`.
- Integration role is guarding assembler diagnostics for the predicated immediate form that aliases `fmov`. Risk: error strings are brittle and any diagnostic wording cleanup will require synchronized updates here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcpy.s`
- Positive encoding/disassembly test for `fcpy`, with feature-gate checks for both `+sve` and `+sme`, plus unknown-disassembly coverage when decoding without SVE.
- Important structure: `CHECK-ENCODING`, `CHECK-INST`, `CHECK-ERROR`, and `CHECK-UNKNOWN` prefixes; the file enumerates the immediate lattice extensively, showing that printed disassembly canonicalizes to `fmov ...` even when source uses `fcpy`.
- Also tests `movprfx` adjacency compatibility. Study note: this file is effectively a reference table for the encodable FP-immediate space of predicated vector copies.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvt-diagnostics.s`
- Negative test for `fcvt` element-width and predicate restrictions.
- Key rejected forms are same-width conversions (`z0.h <- z0.h`, etc.) and use of restricted predicates outside `p0..p7`.
- Serves as parser/semantic guardrail for vector FP-width conversion rules. Risk is mostly diagnostic-string churn.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvt.s`
- Positive assembler/object/disassembler test for cross-width `fcvt` vector conversions among `.h/.s/.d`.
- Encodings verify all legal source/destination width pairings; `movprfx` sequences confirm the instruction is legal after both predicated and unpredicated prefix moves.
- Integration role is ABI/tooling-facing: it locks down emitted opcodes and round-trip disassembly for SVE/SME-gated conversions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvtzs-diagnostics.s`
- Diagnostic coverage for signed FP-to-integer conversion `fcvtzs`.
- Rejects illegal narrowing to `.h` from `.s/.d` and invalid restricted predicates (`p8/m`).
- Study note: unlike plain `fcvt`, same-width forms such as `z0.h, z0.h` are legal in the positive file; this diagnostic file only targets the forbidden source-width combinations.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvtzs.s`
- Positive encoding/disassembly test for `fcvtzs` across legal `.h/.s/.d` destination/source combinations.
- Uses the standard LLVM MC pipeline: assemble with/without features, round-trip through `llvm-objdump`, and check unknown decode when SVE is disabled.
- `movprfx` compatibility is explicitly covered. Risk area: conversions are easy to regress because legal width combinations differ from plain `fcvt`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvtzu-diagnostics.s`
- Negative semantic test for unsigned FP-to-integer conversion `fcvtzu`.
- Mirrors `fcvtzs-diagnostics.s`: rejects illegal `.h` narrowing from `.s/.d` and disallows restricted predicates outside `p0..p7`.
- Integration role is symmetry coverage for signed/unsigned conversion families.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvtzu.s`
- Positive test for `fcvtzu` encodings, disassembly, feature gating, and unknown decode behavior.
- Important symbols are the legal destination/source width pairs and the shared `CHECK-*` prefixes; `movprfx` sequences are reused to ensure prefix legality.
- Study note: this file plus `fcvtzs.s` define the expected opcode split between signed and unsigned zero-rounding conversions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fdiv-diagnostics.s`
- Diagnostic test for predicated vector `fdiv`.
- Validates three semantic constraints: tied source/destination operand equality, legal FP element widths only (`h/s/d`), and restricted predicate range `p0..p7`.
- Useful for understanding that the first data operand is tied to the destination in the predicated form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fdiv.s`
- Positive encoding/disassembly coverage for predicated `fdiv` in `.h/.s/.d` forms.
- Standard MC test matrix verifies SVE/SME gating, round-trip disassembly, and `<unknown>` output without SVE; `movprfx` compatibility is also asserted.
- Integration role is locking down tied-operand arithmetic opcode emission.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fdivr-diagnostics.s`
- Negative test for reverse divide `fdivr`, structurally parallel to `fdiv-diagnostics.s`.
- Checks tied operand matching, invalid widths, and invalid restricted predicates.
- Risk is mainly drift between `fdiv` and `fdivr` diagnostic behavior; this file keeps those families aligned.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fdivr.s`
- Positive encoding/disassembly test for predicated `fdivr` across `.h/.s/.d`.
- Uses the same multi-run harness as sibling arithmetic tests, including `movprfx` adjacency and unknown decode checks.
- Study note: opcode differences from `fdiv` are small, so this file is important regression coverage for decoder tables.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fdup-diagnostics.s`
- Negative test for unpredicated FP immediate duplication `fdup`.
- Rejects non-encodable FP immediates and marks `fdup` as unpredictable after both predicated and unpredicated `movprfx`, with the expected replacement hint.
- Integration role is semantic validation for the alias that broadcasts an FP immediate into an SVE vector.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fdup.s`
- Large positive table for `fdup` immediate encodings over the entire supported FP-immediate lattice.
- Disassembly canonicalizes to `fmov`, so this file doubles as alias behavior coverage; it also checks SVE/SME gating and unknown decode behavior.
- Study note: this is effectively the unpredicated counterpart to `fcpy.s`, sharing immediate encoding rules but different instruction semantics and `movprfx` restrictions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fexpa-diagnostics.s`
- Negative test for `fexpa`, the exponent-lookup instruction.
- Rejects invalid element widths (`.b`, mismatched destination/source widths) and forbids use immediately after `movprfx`.
- Important integration detail: unlike many arithmetic ops, this one is specifically incompatible with `movprfx`, and the diagnostic text codifies that rule.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fexpa.s`
- Positive encoding/disassembly test for `fexpa` over `.h/.s/.d`.
- Feature gating is distinctive: valid with `+sve` or `+ssve-fexpa`, but not plain `+sme`; that is the main configuration detail this file protects.
- Study note: this file is a good reference for secondary feature bits beyond the baseline `sve`/`sme` pair used elsewhere.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmad-diagnostics.s`
- Negative semantic test for predicated `fmad`.
- Covers invalid restricted predicates, width mismatches, and explicitly rejects indexed-element syntax on the last operand for this form.
- Integration role is ensuring the assembler distinguishes the plain four-register predicated form from indexed multiply-add families.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmad.s`
- Positive encoding/disassembly coverage for predicated `fmad` in `.h/.s/.d`.
- Standard `CHECK-*` harness plus `movprfx` compatibility tests verify both opcode emission and legal prefix sequencing.
- Risk area: `fmad`, `fmla`, and `fmsb` are structurally similar, so explicit per-opcode coverage prevents decoder aliasing mistakes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmax-diagnostics.s`
- Negative test for `fmax`, covering both immediate and register forms.
- Immediate form only accepts exactly `0.0` or `1.0`; the file also checks tied operands, width mismatches, and invalid restricted predicates.
- Study note: this file shows LLVM compares the literal value semantically, not just textual spelling, because near-equal decimals are rejected.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmax.s`
- Positive test for both `fmax` immediate and register forms.
- Important details: immediate spellings are canonicalized in disassembly (`#0.000...` prints as `#0.0`), register forms require tied destination/first source, and `movprfx` compatibility is valid for both immediate and register variants.
- Integration role is both parser and encoder coverage for the special two-immediate domain `{0.0, 1.0}`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxnm-diagnostics.s`
- Diagnostic companion for `fmaxnm`, mirroring `fmax-diagnostics.s`.
- Rejects any immediate other than `0.0` or `1.0`, plus tied-operand, width, and predicate violations.
- Risk is accidental divergence from `fmax` rules; this file locks down parity for the non-NaN-propagating variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxnm.s`
- Positive encoding/disassembly test for `fmaxnm` immediate and register forms.
- Like `fmax.s`, it checks literal canonicalization, SVE/SME gating, unknown decode fallback, and `movprfx` compatibility.
- Study note: compare opcode bytes here against `fmax.s` to understand how LLVM separates NaN-handling variants in the instruction tables.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxnmv-diagnostics.s`
- Negative test for horizontal reduction `fmaxnmv`.
- Validates that result operands must be scalar FP registers (`h/s/d`), predicates must be bare `p0..p7`, and the instruction is incompatible with preceding `movprfx`.
- Integration role is guarding a reduction-form syntax that differs materially from the vector-vector arithmetic family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxnmv.s`
- Positive test for scalar-result reductions `fmaxnmv h/s/d`.
- Standard harness verifies encoding, disassembly, feature gating, and unknown decode behavior without extra `movprfx` positive cases because the diagnostics file documents incompatibility.
- Study note: result register class is part of the semantic contract; this file is a direct reference for that shape.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxv-diagnostics.s`
- Diagnostic test for `fmaxv`, parallel to `fmaxnmv-diagnostics.s`.
- Rejects byte-result form, malformed predicates with suffixes or out-of-range indices, non-FP result registers, and use after `movprfx`.
- Risk is parser confusion between predicate-as-mask and predicate-as-selector syntax; this file keeps that strict.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxv.s`
- Positive scalar-result reduction coverage for `fmaxv`.
- Confirms legal `h/s/d` result types, SVE/SME gating, and decoder behavior when SVE is absent.
- Integration role is the NaN-propagating counterpart to `fmaxnmv.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmin-diagnostics.s`
- Negative test for `fmin`, symmetric with `fmax-diagnostics.s`.
- Immediate form only accepts `0.0` or `1.0`; also checks tied operands, invalid widths, and invalid restricted predicates.
- Study note: this is another good place to see LLVM’s exact floating-literal validation messages.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmin.s`
- Positive test for `fmin` immediate and register encodings.
- Covers literal canonicalization, SVE/SME gating, unknown decode output, and valid `movprfx` prefixing for both immediate and vector forms.
- Integration role is the minimum-side mirror of `fmax.s`, preventing asymmetric regressions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fminnm-diagnostics.s`
- Diagnostic test for `fminnm`, matching the rule set of `fmin` but for the non-NaN-propagating form.
- Rejects invalid immediates, tied-operand mismatches, bad widths, and invalid predicates.
- Risk area is consistency with `fmaxnm`; both files encode the shared immediate-domain constraint.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fminnm.s`
- Positive encoding/disassembly coverage for `fminnm` immediate and register forms.
- Uses the usual LLVM MC matrix and includes `movprfx` compatibility checks for immediate and vector cases.
- Study note: compare against `fmin.s` for opcode-table differences only; semantics and parser shape are intentionally parallel.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fminnmv-diagnostics.s`
- Negative test for reduction `fminnmv`.
- Enforces bare restricted predicates, scalar FP result registers only, and `movprfx` incompatibility.
- Integration role is symmetry coverage with `fmaxnmv-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fminnmv.s`
- Positive reduction-form coverage for `fminnmv h/s/d`.
- Standard checks validate feature gating, encoding bytes, and unknown disassembly when SVE decoding is disabled.
- Study note: reduction instructions are concise in syntax but easy to misparse; this file is a compact reference.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fminv-diagnostics.s`
- Diagnostic test for `fminv`, the NaN-propagating reduction form.
- Rejects invalid result classes, bad predicates, and use after `movprfx`.
- Risk is shared with other reduction tests: the semantic shape is distinct from predicated vector arithmetic despite similar mnemonic family names.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fminv.s`
- Positive encoding/disassembly test for `fminv h/s/d`.
- Confirms legal scalar FP results, SVE/SME gating, and unknown decode behavior.
- Integration role is the minimum-side reduction analogue of `fmaxv.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmla-diagnostics.s`
- Negative coverage for both predicated vector `fmla` and indexed-lane `fmla` forms.
- Important constraints: restricted predicates for the predicated form, width legality, restricted lane-source Z-register ranges (`z0..z7` for `.h/.s`, `z0..z15` for `.d`), lane bounds, and special `movprfx` rule disallowing predicated `movprfx` before indexed `fmla`.
- Study note: this file exposes two assembler forms under one mnemonic, making it especially useful for understanding operand-shape dispatch.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmla.s`
- Positive encoding/disassembly test for predicated `fmla` and indexed-lane `fmla`.
- Encodes the lane-form maxima (`z7.h[7]`, `z7.s[3]`, `z7.d[1]`) and verifies valid `movprfx` usage: both predicated/unpredicated before the predicated form, but only unpredicated before indexed form.
- Integration role is high-value because indexed-lane encodings have extra ABI/tooling sensitivity around lane number and restricted register ranges.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmls-diagnostics.s`
- Diagnostic twin of `fmla-diagnostics.s` for subtracting multiply-add `fmls`.
- Covers invalid predicates, width mismatches, restricted vector register ranges for indexed form, lane bounds, and predicated-`movprfx` incompatibility before indexed form.
- Risk is divergence from `fmla`; this file enforces identical operand-shape rules with a different opcode.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmls.s`
- Positive assembler/disassembler test for predicated and indexed `fmls`.
- Validates encoding of the same maximal lane operands as `fmla.s`, plus legal prefixing patterns with `movprfx`.
- Study note: useful paired reference with `fmla.s` when reading the SVE multiply-accumulate table layout.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmov-diagnostics.s`
- Broad negative test for SVE `fmov` aliases and immediate forms.
- Covers invalid predicate suffix for predicated immediate form, non-encodable FP immediates in both unpredicated and predicated variants, and `movprfx` incompatibility for the unpredicated immediate-broadcast form.
- Integration role is larger than most diagnostics files because `fmov` here aliases both integer-zero `mov` output and FP-immediate vector broadcasts.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmov.s`
- Large positive table for SVE `fmov` forms: zero-immediate broadcast, unpredicated FP-immediate broadcast, and predicated FP-immediate copy.
- Important observations: `#0.0` on unpredicated forms disassembles as integer `mov zN.<t>, #0`; predicated forms stay `fmov`; the predicated immediate lattice matches `fcpy`, while the unpredicated lattice matches `fdup`.
- This file is a central alias/canonicalization reference for LLVM’s SVE assembler and disassembler. Risk: any mnemonic-printing policy change will touch many checks here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmsb-diagnostics.s`
- Negative test for predicated `fmsb`.
- Rejects invalid restricted predicates, illegal element widths, and indexed last operands, confirming this form is plain four-register predicated arithmetic only.
- Integration role is keeping the fused multiply-subtract mnemonic distinct from indexed-lane MAC forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmsb.s`
- Positive encoding/disassembly coverage for predicated `fmsb` in `.h/.s/.d`.
- Standard harness also verifies legal `movprfx` prefixing and unknown decode behavior without SVE.
- Study note: paired with `fmad.s`, this is a compact opcode-family regression test for fused multiply operations.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmul-diagnostics.s`
- Extensive negative test for `fmul` covering three assembler shapes: immediate predicated form, predicated vector form, and indexed-lane form.
- Key rules: immediate form only accepts `0.5` or `2.0`; indexed-lane form enforces restricted Z-register ranges and lane bounds; predicated form requires tied destination/first source, legal widths, and `p0..p7`; plain vector or indexed forms are incompatible with prior `movprfx`.
- This is one of the richer study files because it shows how one mnemonic maps to multiple operand grammars with different semantic restrictions.
