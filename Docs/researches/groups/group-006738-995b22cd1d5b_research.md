## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlalb-diagnostics.s`
Negative `llvm-mc`/`FileCheck` coverage for `smlalb` operand validation under `-triple=aarch64 -mattr=+sve2`. It checks bad indexed source registers (`z8`/`z16`), lane bounds (`h[0..7]`, `s[0..3]`), illegal widening element combinations, and predicated `movprfx` hazards; this ties directly to the AArch64 MC diagnostic path and is brittle to exact error text and operand-range policy changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlalb.s`
Assembler/disassembler regression for legal `smlalb` encodings, using `CHECK-INST`, `CHECK-ENCODING`, feature gating (`CHECK-ERROR`), and unknown decoding with `llvm-objdump --mattr=-sve2`. It covers vector and indexed forms plus legal `movprfx` adjacency, so it validates parser, encoder, object emission, and pretty-printer behavior; main risk is byte-level brittleness if opcode layouts or mnemonic formatting change.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlalt-diagnostics.s`
Negative MC test for `smlalt` with the same indexed-lane structure as `smlalb`, but for the top-half multiply-accumulate variant. Important checks are invalid indexed register classes, lane limits, illegal element widths, and predicated `movprfx` unpredictability; this is a parser/diagnostic regression test whose sharp edge is exact wording dependence.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlalt.s`
Positive encoding test for `smlalt` across direct and indexed forms, with `+sve2` and `+sme` accepted and plain AArch64 rejected. It integrates assembler, encoder, and objdump decoding paths and records canonical bytes plus `<unknown>` fallback without SVE2; study note is that only the opcode field differs from `smlalb`, so this file is useful for opcode-family comparison.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlslb-diagnostics.s`
Diagnostic coverage for `smlslb`, focused on the subtract-long bottom-half form. The file verifies invalid indexed registers, out-of-range lanes, bad widening element widths, and predicated `movprfx` restrictions; risks are mostly maintenance churn in diagnostic phrasing or operand-class rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlslb.s`
Positive MC regression for `smlslb`, checking assembly text, exact bytes, feature requirements, and unknown decode when `-sve2` is forced during disassembly. It covers vector, indexed, and `movprfx`-adjacent forms, so it anchors the full encode/decode contract for this subtract-long opcode family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlslt-diagnostics.s`
Negative parser test for `smlslt`, mirroring `smlslb` but for the top-half source selection. Important symbols are the `CHECK` lines for lane ranges and `movprfx` unpredictability; integration role is strict assembler diagnostic regression, with limited coverage beyond the shown operand classes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlslt.s`
Legal-form encoding/disassembly test for `smlslt` under SVE2/SME, with explicit unknown disassembly when SVE2 is disabled. It verifies direct and indexed operand forms plus `movprfx` sequencing, and is mainly risky only because opcode bytes and disassembly spelling are pinned exactly.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smulh-diagnostics.s`
Negative MC test for `smulh`, specifically illegal element-width pairings and incompatible `movprfx` sequencing. Unlike the widening lane-indexed families, this file is narrow: it targets element-width validation and the “replace `movprfx` with `mov`” diagnostic, so it is a focused parser guardrail.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smulh.s`
Positive encoding test for `smulh` across `.b/.h/.s/.d` vector widths, with `CHECK-ERROR` ensuring SVE2/SME gating and `CHECK-UNKNOWN` ensuring no accidental non-SVE2 decode. Its integration role is to pin canonical encodings for the elementwise signed multiply-high family; study note is the absence of indexed forms here versus `sqdmulh`/`sqrdmulh`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smullb-diagnostics.s`
Negative test for `smullb`, covering invalid indexed registers, indexed lane ranges, illegal widening widths, and `movprfx` incompatibility. This is assembler-only validation for the bottom-half signed widening multiply path, and it is intentionally diagnostic-text sensitive.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smullb.s`
Positive regression for `smullb` encodings in normal and indexed forms. `CHECK-INST`/`CHECK-ENCODING`/`CHECK-UNKNOWN` bind the instruction across assembly and disassembly paths; study note is that this file is the non-accumulating widening baseline that related `sqdm*` files build on.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smullt-diagnostics.s`
Diagnostic companion for `smullt`, validating the top-half widening form’s register restrictions, lane limits, illegal widths, and `movprfx` hazard handling. Integration is straight MC parser regression; risk is low semantic breadth but high sensitivity to emitted error text.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smullt.s`
Positive `smullt` coverage for direct and indexed encodings, with SVE2/SME requirement checks and non-SVE2 unknown disassembly. It plays the same role as `smullb.s` but for the top-half source selection, useful when comparing opcode-bit differences across the pair.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/splice-diagnostics.s`
Negative parser test for `splice`, centered on operand-shape rules rather than numeric lanes or immediates. It checks element-size mismatches, malformed vector lists, illegal predicate decorations (`p0/z`, `p0/m`), restricted predicate range (`p0..p7`), and `movprfx` hazards; this file is important because `splice` has a distinct register-list syntax surface.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/splice.s`
Positive encoding/disassembly test for `splice` across `.b/.h/.s/.d` element sizes using `{ zN, zN+1 }` lists and restricted predicates. It validates that parser, encoder, and decoder all preserve the special list syntax and feature gating; main risk is brittleness around pretty-print spacing and list formatting.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqabs-diagnostics.s`
Negative coverage for predicated `sqabs`, with one notable feature interaction: `p0/z` is rejected as requiring `sme2p2 or sve2p2`, while `p8/m` triggers the restricted-predicate diagnostic. This makes the file useful for studying how feature gating and operand validation are ordered in the assembler.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqabs.s`
Positive test for predicated `sqabs` on all element widths, plus `movprfx`-adjacent legal forms. It uses the standard MC/objdump harness to pin bytes, feature requirements, and disassembly spelling; study note is that this file exercises merging predicates (`p7/m`) rather than zeroing forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqadd-diagnostics.s`
Negative MC file for predicated saturating add, focusing on destructive-form invariants: destination must equal the first source, element widths must match, and predicate must be a restricted merging predicate. It integrates with the parser’s operand-consistency checks rather than deep encoding logic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqadd.s`
Positive regression for `sqadd` across widths, with legal destructive predicated forms and compatible `movprfx` sequencing. This file is a good reference for the standard SVE2 predicated destructive binary-op test pattern: assembly bytes, feature gate, objdump decode, and non-SVE2 unknown fallback.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqcadd-diagnostics.s`
Diagnostic coverage for `sqcadd`, checking destructive destination matching, rotation-immediate legality (`90` or `270` only), and predicated `movprfx` incompatibility. The important configuration is the immediate parser plus MC sequencing rules, not lane/index validation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqcadd.s`
Positive encoding test for `sqcadd` on all widths with both allowed rotations and one legal `movprfx` case. It binds the complex-rotation immediate encoding, SVE2/SME gating, and disassembly spelling; study note is that this is a compact model for immediate-field encoding tests with no indexed lanes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalb-diagnostics.s`
Negative test for saturating doubling multiply-accumulate long bottom-half forms, covering invalid indexed registers, lane bounds, illegal widening widths, and predicated `movprfx` hazards. It is the saturating/doubling analogue of `smlalb-diagnostics.s`, so it is useful for comparing semantic families sharing operand rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalb.s`
Positive regression for `sqdmlalb` direct and indexed encodings, feature-gated to SVE2/SME with unknown decode when disabled. It integrates parser/encoder/decoder behavior and is especially useful for byte-level comparison against non-saturating `smlalb`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalbt-diagnostics.s`
Negative coverage for `sqdmlalbt`, which in this prompt only exercises invalid element widths and predicated `movprfx` incompatibility. That narrower scope suggests the operand surface is simpler than the indexed `...lb/...lt` forms, but the file still anchors assembler diagnostics for the opcode family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalbt.s`
Positive encoding test for `sqdmlalbt` across legal widths and one `movprfx` adjacency case. It mainly pins opcode bytes and feature requirements for the non-indexed bottom/top variant, with limited operand-shape coverage beyond the shown direct forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalt-diagnostics.s`
Negative parser test for `sqdmlalt`, checking indexed source register range, lane range, invalid widening widths, and predicated `movprfx` sequencing. Its integration role is the same as other indexed saturating widening forms: strict MC operand diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalt.s`
Positive regression for `sqdmlalt` in direct and indexed forms, with bytes, pretty-printing, feature gating, and unknown decode all asserted. Study note: compare its encoding deltas against `sqdmlalb.s` to identify the opcode bit that selects top vs bottom halves.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlslb-diagnostics.s`
Negative `sqdmlslb` coverage for invalid indexed registers, bad lane bounds, illegal widening widths, and predicated `movprfx` hazards. This anchors diagnostics for saturating doubling multiply-subtract long bottom-half parsing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlslb.s`
Positive encoding/disassembly test for `sqdmlslb`, covering both vector and indexed forms and standard SVE2/SME gating. It integrates the subtract-long saturating family into the MC regression suite, with exact bytes as the most brittle dimension.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlslbt-diagnostics.s`
Negative file for `sqdmlslbt`, limited to illegal element widths and predicated `movprfx` incompatibility. It is a small but important harness entry because these simpler non-indexed variants still need explicit parser and sequencing coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlslbt.s`
Positive regression for legal `sqdmlslbt` encodings and one legal `movprfx` pairing. It exists mainly to pin opcode bytes and mnemonic formatting for the non-indexed saturating subtract variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlslt-diagnostics.s`
Negative parser test for `sqdmlslt`, checking out-of-range indexed source registers, lane bounds, invalid widening widths, and predicated `movprfx` diagnostics. It is structurally parallel to `sqdmlslb-diagnostics.s`, making it useful for half-selection comparisons.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlslt.s`
Positive `sqdmlslt` encoding/decoding test for direct and indexed forms. The file’s role is to lock the top-half saturating subtract-long opcode family into the assembler/disassembler contract, especially around indexed lane bytes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmulh-diagnostics.s`
Negative test for `sqdmulh`, covering indexed-vector register restrictions (`z8`/`z16`), lane limits across `.h/.s/.d`, illegal element-width pairings, some outright invalid indexed `.b` forms, and `movprfx` incompatibility. It is richer than `smulh-diagnostics.s` because the saturating doubling form supports indexed lanes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmulh.s`
Positive regression for `sqdmulh` on full-vector and indexed-lane forms across `.b/.h/.s/.d`, with standard feature-gating and unknown decode checks. This file ties together the parser and encoder for both elementwise and scalar-lane sourced variants; study note is the lane range progression `[7,3,1]` by width.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmullb-diagnostics.s`
Negative coverage for `sqdmullb`, validating indexed register limits, lane bounds, illegal widening widths, and `movprfx` hazards. It is the saturating/doubling widening-multiply counterpart to `smullb-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmullb.s`
Positive encoding test for `sqdmullb` direct and indexed forms, with SVE2/SME gating and non-SVE2 unknown disassembly. It anchors bytes for the saturating widening multiply bottom-half family and is useful for comparison against `smullb` and `sqdmlalb`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmullt-diagnostics.s`
Diagnostic companion for `sqdmullt`, exercising invalid indexed registers, lane ranges, illegal widening widths, and `movprfx` sequencing. Integration role is straightforward MC parser validation for the top-half saturating widening multiply.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmullt.s`
Positive `sqdmullt` regression for legal encodings and disassembly, including indexed forms and feature requirements. It provides the opcode-level top-half counterpart to `sqdmullb.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqneg-diagnostics.s`
Negative predicated `sqneg` test mirroring `sqabs-diagnostics.s`: `p0/z` currently fails via missing `sme2p2 or sve2p2`, `p8/m` fails restricted-predicate validation, and mismatched element widths are rejected. This is mainly a feature-gating and predicate-class regression.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqneg.s`
Positive encoding/disassembly test for predicated `sqneg` across all vector widths, plus legal `movprfx` adjacency. It pins bytes and pretty-printing for the predicated unary saturating negate family; study note is the near-parallel structure with `sqabs.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdcmlah-diagnostics.s`
Negative test for `sqrdcmlah`, covering illegal width combinations, restricted indexed source register ranges, lane bounds (`h[0..3]`, `s[0..1]`), illegal complex rotations (only `0/90/180/270` allowed), and predicated `movprfx` hazards. This is one of the richer parser files because it exercises width, lane, register-class, and immediate validation simultaneously.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdcmlah.s`
Positive regression for `sqrdcmlah` over full-vector and indexed-lane forms, all legal rotations, feature gating, and both direct and indexed disassembly cases. It integrates parser, immediate-field encoding, indexed-lane encoding, and objdump pretty-printing; study note is that it is a strong reference for mixed immediate-plus-indexed SVE2 encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdmlah-diagnostics.s`
Negative `sqrdmlah` coverage for indexed register restrictions, lane bounds across `.h/.s/.d`, and predicated `movprfx` incompatibility. It does not spend effort on width mismatches, so its main job is lane/register validation for both full-vector and indexed forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdmlah.s`
Positive encoding/disassembly test for `sqrdmlah` on vector and indexed-lane forms. It binds legal bytes and disassembly spelling, with `movprfx` compatibility examples; study note is the clear opcode-family relation to `sqrdmlsh` and `sqrdmulh`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdmlsh-diagnostics.s`
Negative parser test for `sqrdmlsh`, focused on invalid indexed registers, lane ranges, and predicated `movprfx` hazards. Integration role is assembler regression for the subtract variant of the rounded doubling multiply-add family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdmlsh.s`
Positive regression for legal `sqrdmlsh` encodings in full-vector and indexed-lane forms. It cross-checks assembly, encoding, and disassembly behavior and is most useful when compared byte-for-byte with `sqrdmlah.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdmulh-diagnostics.s`
Negative coverage for `sqrdmulh`, validating indexed register class restrictions, lane bounds, illegal width combinations, invalid indexed `.b` forms, and `movprfx` incompatibility. The study value is in comparing it with `sqdmulh-diagnostics.s`: same lane grammar, different opcode family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdmulh.s`
Positive test for `sqrdmulh` across direct vector widths and indexed-lane forms. It anchors bytes and decode text for the rounded saturating doubling multiply-high family, including width-specific lane maxima `[7,3,1]`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshl-diagnostics.s`
Negative predicated destructive test for `sqrshl`, checking destination/source identity, element-width matching, and valid restricted merging predicates. This follows the standard SVE2 predicated binary-op diagnostic template and mainly protects parser invariants.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshl.s`
Positive regression for `sqrshl` predicated destructive forms across widths, plus legal `movprfx` adjacency. It validates encoding bytes, SVE2/SME gating, and disassembly formatting; study note is its close structural relationship to `sqshl.s`, minus immediate forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshlr-diagnostics.s`
Negative coverage for `sqrshlr`, with the same destructive-register, width-match, and predicate restrictions as `sqrshl-diagnostics.s`. The file exists to keep the “rounding right” variant from drifting in parser behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshlr.s`
Positive `sqrshlr` encoding/disassembly test for legal predicated destructive forms and `movprfx` compatibility. Its integration role is to pin the opcode delta relative to `sqrshl` while reusing the same operand contract.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshrnb-diagnostics.s`
Negative test for `sqrshrnb`, checking per-width immediate ranges (`1..8`, `1..16`, `1..32`), invalid narrowing width combinations, and `movprfx` incompatibility. It is a classic immediate-narrowing parser test, with no indexed lanes or predicates.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshrnb.s`
Positive encoding test for `sqrshrnb`, using `--no-print-imm-hex` during objdump to stabilize immediate formatting. It pins legal immediate endpoints for each narrowing width and feature gating; study note is that these “nb/nt” files are good references for immediate-field layout in narrowing instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshrnt-diagnostics.s`
Diagnostic companion for `sqrshrnt`, covering the same immediate ranges, invalid element widths, and `movprfx` hazard as `sqrshrnb-diagnostics.s`. The only semantic difference is top-half destination selection, so the file mainly guards opcode-specific acceptance.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshrnt.s`
Positive regression for `sqrshrnt` immediates and encodings, again using `--no-print-imm-hex`. It anchors the top-half narrowing opcode bytes and disassembly spelling.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshrunb-diagnostics.s`
Negative parser test for unsigned narrowing `sqrshrunb`, validating the same immediate bands and invalid width combinations as the signed narrowing files, plus `movprfx` incompatibility. This is the unsigned-output variant of the rounding narrowing family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshrunb.s`
Positive encoding/disassembly test for `sqrshrunb` with width-specific endpoint immediates and feature gating. It mainly documents the opcode bytes for unsigned narrowing plus stable decimal immediate printing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshrunt-diagnostics.s`
Negative coverage for `sqrshrunt`, mirroring `sqrshrunb-diagnostics.s` but for the top-half narrowing destination. Immediate-range validation and `movprfx` sequencing are the key study points.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshrunt.s`
Positive regression for `sqrshrunt` legal endpoint immediates and bytes. Integration-wise it is the top-half unsigned narrowing partner to `sqrshrunb.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshl-diagnostics.s`
Rich negative test for `sqshl`, covering immediate-range validation for immediate forms, destructive destination/source identity for both register and immediate forms, width matching, and restricted merging predicates. This file is useful because it shows both operand-shifted and immediate-shifted encodings sharing the same mnemonic family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshl.s`
Positive MC regression for `sqshl` across predicated register-shift forms and predicated immediate-shift forms, with endpoint immediates for each width. It exercises `--no-print-imm-hex` stability, feature gating, non-SVE2 unknown decode, and legal `movprfx` adjacency for both subformats; main risk is high brittleness because many encoding lanes are pinned in one file.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshlr-diagnostics.s`
Negative parser test for `sqshlr`, limited to destructive-register matching, width matching, and predicate restrictions for the register-shifted form. It is intentionally smaller than `sqshl-diagnostics.s` because there is no immediate subformat shown here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshlr.s`
Positive regression for `sqshlr` predicated destructive register-shift forms with standard bytes/feature/objdump checks. It anchors the opcode-specific disassembly while sharing the same operand contract as `sqshl`’s register form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshlu-diagnostics.s`
Negative immediate-form test for `sqshlu`, validating width-specific immediate ranges, destructive destination/source identity, width matching, and restricted merging predicates. This is the unsigned-output immediate shift-left counterpart to `sqshl-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshlu.s`
Positive encoding/disassembly regression for `sqshlu` immediate forms across widths and endpoint immediates. It integrates parser, immediate encoding, and disassembly formatting, and its bytes are a useful contrast against `sqshl.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshrnb-diagnostics.s`
Negative test for `sqshrnb`, verifying valid narrowing-right-shift immediate bands, invalid width combinations, and `movprfx` incompatibility. It is the non-rounding signed narrowing baseline for the later `sqrshr*` family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshrnb.s`
Positive regression for `sqshrnb` endpoint immediates and bytes, with stable decimal disassembly. The file’s role is to pin the non-rounding signed narrow-bottom encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshrnt-diagnostics.s`
Diagnostic companion for `sqshrnt`, checking the same immediate limits, invalid widths, and `movprfx` hazard as `sqshrnb-diagnostics.s`. It exists to separately guard the top-half narrowing selection.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshrnt.s`
Positive encoding/disassembly test for `sqshrnt` across endpoint immediates. It is the top-half signed narrowing partner to `sqshrnb.s`, useful for opcode-delta study.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshrunb-diagnostics.s`
Negative parser test for `sqshrunb`, covering immediate ranges, invalid narrowing widths, and `movprfx` incompatibility for the unsigned-output non-rounding family. Its structure matches `sqshrnb-diagnostics.s` but with unsigned narrowing semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshrunb.s`
Positive regression for `sqshrunb` legal endpoint immediates and bytes. It ties assembler and objdump behavior together for unsigned narrow-bottom shifts.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshrunt-diagnostics.s`
Negative coverage for `sqshrunt`, mirroring `sqshrunb-diagnostics.s` for the top-half destination. Immediate bounds and `movprfx` sequencing are the central checks.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshrunt.s`
Positive `sqshrunt` encoding/disassembly test with endpoint immediates and feature gating. It serves as the top-half unsigned narrowing variant’s byte-level contract.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqsub-diagnostics.s`
Negative predicated destructive test for `sqsub`, checking destination/source identity, width consistency, and restricted merging predicates. It is the subtract analogue of `sqadd-diagnostics.s` and protects parser-side operand invariants.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqsub.s`
Positive regression for `sqsub` legal predicated destructive forms and compatible `movprfx` sequences. It binds the encoding and disassembly contract for saturating subtract across widths.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqsubr-diagnostics.s`
Negative parser test for `sqsubr`, with the same destructive-form and predicate rules as `sqsub-diagnostics.s`. The study value is in confirming reverse-subtract keeps the same operand contract while changing only opcode semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqsubr.s`
Positive encoding/disassembly test for `sqsubr` legal predicated destructive forms. It pins opcode bytes and legal `movprfx` adjacency for the reverse subtract variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqxtnb-diagnostics.s`
Negative test for `sqxtnb`, focused on illegal narrowing width pairs and `movprfx` incompatibility. There are no immediates, predicates, or lanes here, so the file isolates width validation for the signed narrow-bottom family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqxtnb.s`
Positive regression for `sqxtnb` legal narrowing pairs (`h->b`, `s->h`, `d->s`) and their exact encodings. It is a concise reference for SVE2 narrow-bottom syntax and byte patterns.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqxtnt-diagnostics.s`
Diagnostic companion for `sqxtnt`, checking the same illegal width combinations and `movprfx` hazards as `sqxtnb-diagnostics.s`. It exists to keep the top-half narrowing opcode separately covered.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqxtnt.s`
Positive encoding/disassembly test for `sqxtnt` legal narrowing pairs. It is the top-half partner to `sqxtnb.s`, mainly useful for opcode comparison.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqxtunb-diagnostics.s`
Negative width-validation test for `sqxtunb`, plus `movprfx` incompatibility. This is the unsigned-output version of the signed narrowing extract family and keeps parser behavior explicit despite the simple syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqxtunb.s`
Positive regression for `sqxtunb` legal narrowing encodings from signed wider to unsigned narrower outputs. It pins bytes and canonical disassembly for the bottom-half variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqxtunt-diagnostics.s`
Negative companion for `sqxtunt`, checking invalid width combinations and `movprfx` hazards. The operand surface is simple, so this file mostly exists to prevent silent parser drift.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqxtunt.s`
Positive encoding/disassembly test for `sqxtunt` legal narrowing pairs. It anchors the top-half unsigned narrowing opcode bytes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/srhadd-diagnostics.s`
Negative predicated destructive test for `srhadd`, verifying destination/source identity, width matching, and restricted merging predicates. It is the signed rounding halving-add version of the standard binary predicated parser pattern.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/srhadd.s`
Positive regression for `srhadd` predicated destructive forms and legal `movprfx` adjacency. It binds bytes, disassembly, and feature gating for the rounding halving-add family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sri-diagnostics.s`
Negative immediate test for `sri`, validating per-width immediate ranges (`1..8/16/32/64`), rejecting width mismatches, and flagging `movprfx` incompatibility. This is a clean immediate-field parser reference with no predicate or lane complexity.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sri.s`
Positive encoding/disassembly test for `sri` across all widths with endpoint immediates and `--no-print-imm-hex` for stable output. It anchors the insert-right-shift immediate encoding family and its feature gate.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/srshl-diagnostics.s`
Negative parser test for predicated destructive `srshl`, checking destination/source identity, width matching, and restricted merging predicates. It is the non-saturating signed rounding shift-left counterpart to `sqrshl-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/srshl.s`
Positive regression for `srshl` legal predicated destructive forms plus standard `movprfx` compatibility cases. It ties parser, encoder, and disassembler together for the non-saturating signed rounding shift family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/srshlr-diagnostics.s`
Negative coverage for `srshlr`, with the familiar destructive-register and restricted-predicate checks. Its role is to keep the “right” opcode variant from reusing the wrong parser tables.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/srshlr.s`
Positive encoding/disassembly test for `srshlr` predicated destructive forms and legal `movprfx` adjacency. It is structurally parallel to `srshl.s`, differing mainly in opcode bits.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/srshr-diagnostics.s`
Negative immediate-form test for predicated destructive `srshr`, covering width-specific immediate ranges, destination/source identity, width matching, and restricted merging predicates. This file is a good study note for how immediate predicated destructive instructions validate both the shift amount and destructive operand invariant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/srshr.s`
Positive regression for `srshr` across widths with endpoint immediates, stable decimal disassembly, feature gating, and legal `movprfx` adjacency. It pins the full assembler/encoder/disassembler contract for the signed rounding shift-right immediate family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/srsra-diagnostics.s`
Negative parser test for `srsra`, validating width-specific immediate ranges, width matching, and predicated `movprfx` incompatibility. Unlike predicated `srshr`, this form is non-predicated and accumulative, so the file mainly guards immediate parsing and sequencing behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/srsra.s`
Positive encoding/disassembly test for `srsra` endpoint immediates and one legal `movprfx` case. It binds bytes and feature gating for the signed rounding shift-right-accumulate family; study note is the absence of predicate operands compared with `srshr.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sshllb-diagnostics.s`
Negative test for `sshllb`, covering per-width immediate ranges starting at zero (`0..7/15/31`), invalid widening width combinations, and `movprfx` incompatibility. This file is useful because widening-left-shift instructions use zero-inclusive immediates, unlike the narrowing-right-shift families.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sshllb.s`
Positive regression for `sshllb` legal endpoint immediates and widening width pairs. It pins bytes and disassembly for the signed shift-left-long bottom-half family and is a compact reference for zero-based immediate encoding.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sshllt-diagnostics.s`
Diagnostic companion for `sshllt`, checking the same zero-inclusive immediate ranges, invalid widening widths, and `movprfx` hazards as `sshllb-diagnostics.s`. It exists to keep top-half widening behavior distinct in the assembler tables.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sshllt.s`
Positive encoding/disassembly test for `sshllt` legal widening forms and endpoint immediates. It is the top-half partner to `sshllb.s`, primarily useful for opcode comparison.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssra-diagnostics.s`
Negative immediate parser test for `ssra`, covering width-specific `1..8/16/32/64` ranges, rejecting width mismatches, and flagging predicated `movprfx` incompatibility. It integrates with the MC immediate parser and sequencing checks for the non-rounding signed shift-right-accumulate family, with the usual risk of brittle diagnostic wording.
