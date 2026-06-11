## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilehs.s`
Positive MC regression for `whilehs`: the RUN matrix drives `llvm-mc`/`llvm-objdump` under `+sme2` and `+sve2p1`, plus feature-disabled failure and encode-disassemble-roundtrip checks via `CHECK-INST`, `CHECK-ENCODING`, `CHECK-ERROR`, and `CHECK-UNKNOWN`. It covers PN forms and paired-predicate list forms over `.b/.h/.s/.d`, `vlx2`/`vlx4`, and `xzr`; this file anchors opcode bits, printer spelling, and unknown-decoding fallback, but only for sampled operands.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilele-diagnostics.s`
Negative parser coverage for `whilele`, using `not llvm-mc` and exact `FileCheck` diagnostics with `[[ @LINE-1 ]]` references. Important failures are bad pattern `vlx1`, too few operands, missing PN element suffix, out-of-range `pn7`, and malformed/nonconsecutive predicate lists; the risk is expected brittleness to wording or column changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilele.s`
Positive encoding/disassembly test for `whilele` gated by `+sme2` or `+sve2p1`. It mirrors the `whilehs` structure but for the `le` relation, validating PN vs `{pN,pN+1}` spellings, element-size encodings, `vlx2`/`vlx4`, and feature-disabled `<unknown>` behavior; study it beside the diagnostics file to separate syntax rules from opcode coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilelo-diagnostics.s`
Diagnostic-only test for `whilelo` syntax and operand validation. It fixes expected error text for invalid `vlx1`, missing fourth operand, missing predicate suffix, out-of-range PN registers, and bad predicate-list construction, so its integration role is assembler diagnostic stability rather than encoding coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilelo.s`
Encoding regression for `whilelo`, again spanning assembly, disassembly, feature gating, and roundtrip re-encoding. Important visible symbols are the PN8..PN15 forms, pair-list forms `{p0,p1}` through `{p14,p15}`, `.b/.h/.s/.d` suffixes, and `CHECK-UNKNOWN`; risk is that only a few register combinations exercise the underlying decoder tables.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilels-diagnostics.s`
Negative coverage for `whilels`, structurally matching the other diagnostics files. It is mainly about parser contracts: accepted PN range, required suffixes, valid vector-list pairing, and operand-count/pattern errors; exact messages make it useful but fragile if diagnostics are rephrased.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilels.s`
Positive MC test for `whilels`, with the same RUN harness as the other `while*` files. It validates instruction text, byte encodings, required features (`sme2` or `sve2p1`), and object-disassembly stability across predicate-register and pair-list syntaxes; practical study note: compare bit patterns against `whilelo.s`/`whilelt.s` to see relation-specific opcode fields.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilelt-diagnostics.s`
Assembler diagnostic test for `whilelt`. It checks invalid pattern selection, missing operands, missing PN suffixes, PN-range enforcement, and invalid predicate lists, so it complements the positive file by pinning the parser’s rejection path.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilelt.s`
Positive opcode/pretty-printer regression for `whilelt`. Key configuration is the dual acceptance of `+sme2` and `+sve2p1`, plus `CHECK-UNKNOWN` under disabled features; visible operands cover PN and paired-list forms across all element sizes and `vlx2`/`vlx4`, giving broad but still sampled MC coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/zipq1-diagnostics.s`
Small negative test for `zipq1` element-width checking under `+sve2p1`. It only covers mismatched suffix combinations (`h` with `s`, `d` with `s`), so its role is narrow but important for semantic validation before encoding selection.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/zipq1.s`
Positive encoding test for `zipq1`, notable because the feature requirement is `+sme2p1` or `+sve2p1` rather than plain `sme2`. It exercises `.b/.h/.s/.d` lanes, disassembly, roundtrip encoding, and feature-disabled `<unknown>` decoding; study note: encodings differ mainly in element-width field and opcode subfield for `q1`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/zipq2-diagnostics.s`
Companion negative test for `zipq2`, again focused only on invalid element-width pairings. It stabilizes parser rejection behavior but does not cover register range or feature toggling beyond `+sve2p1`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/zipq2.s`
Positive MC regression for `zipq2`, mirroring `zipq1.s` with the `q2` opcode field. Dependencies are `llvm-mc`, `llvm-objdump`, `FileCheck`, and `sed`; integration-wise it protects encoding tables, asm printer text, and feature gating for SVE2p1/SME2p1 zip-quarter operations.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/bfcvt_z-diagnostics.s`
Negative validation for predicated `bfcvt` under `+sve2p2`. It checks invalid operands, invalid width combinations, restricted predicates `p0..p7`, and the special “unpredictable after movprfx” diagnostic, so it covers both operand semantics and MC hazard checking.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/bfcvt_z.s`
Positive test for predicated `bfcvt z?.h, p?/z, z?.s`, gated by `+sve2p2` or `+sme2p2`. It validates three encodings, feature-disabled `<unknown>` decoding, and roundtrip re-encoding; study note: this file shows the restricted-predicate `/z` unary-conversion pattern reused across many SVE2p2 conversion tests.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/bfcvtnt_z-diagnostics.s`
Diagnostic test for `bfcvtnt`, concentrating on invalid source/destination widths, restricted predicates, and forbidden `movprfx` adjacency. Its exact messages make it the semantic guardrail for the much smaller positive encoding sample.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/bfcvtnt_z.s`
Positive encoding coverage for `bfcvtnt z?.h, p?/z, z?.s`. Important visible configuration is the dual `+sve2p2`/`+sme2p2` acceptance and the use of `llvm-objdump --mattr=-sme2` for unknown decoding; this protects the non-top-half BF16 narrowing opcode and printer.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/compact-diagnostics.s`
Negative parser test for `compact`, which uses an unqualified restricted predicate (`p0..p7`, no `/z` or `/m`). It checks width mismatches, invalid predicate decorations/suffixes, restricted-range enforcement, and `movprfx` hazards; the study takeaway is that `compact` has stricter predicate syntax than the `/z` conversion family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/compact.s`
Positive test for `compact zD.{b|h}, pN, zM.{b|h}` with representative `b` and `h` forms. RUN lines cover assembly, disassembly, feature gating, and roundtrip encoding; risk is limited width coverage, since only byte and halfword forms appear.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/directive-arch-negative.s`
Assembler-directive negative test: `.arch armv9-a+sve2p2` is immediately canceled by `.arch armv9-a+nosve2p2`, and `bfcvtnt` must fail. Its integration role is feature-state tracking inside the assembler rather than instruction encoding itself.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/directive-arch.s`
Positive directive test showing `.arch armv9-a+sve2p2` is enough to accept `bfcvtnt`. It is minimal but important because it validates inline architecture selection independent of command-line `-mattr`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/directive-arch_extension-negative.s`
Negative `.arch_extension` test: enable `sve2p2`, disable it with `nosve2p2`, then require failure on `bfcvtnt`. It covers the extension-state toggle path, not opcode semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/directive-arch_extension.s`
Positive `.arch_extension sve2p2` acceptance test for one representative opcode. Integration-wise it confirms the extension directive updates feature bits seen by the AArch64 assembler.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/directive-cpu-negative.s`
Negative `.cpu` feature-toggle test: `generic+sve2p2` followed by `generic+nosve2p2` must reject `fcvtnt`. It ensures CPU-string parsing and feature removal propagate into instruction availability.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/directive-cpu.s`
Positive `.cpu generic+sve2p2` smoke test using `fcvtnt`. The file is intentionally tiny; its value is in exercising the CPU-feature front door rather than the conversion opcode itself.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/expand-diagnostics.s`
Diagnostic coverage for `expand`, the counterpart to `compact` using plain restricted predicates. It checks width mismatches across `.b/.h/.s/.d`, rejects `/z` and `/m` predicate modifiers, enforces `p0..p7`, and verifies `movprfx` unpredictability.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/expand.s`
Positive encoding file for `expand` across `.b/.h/.s/.d`. The RUN matrix is the standard SVE2p2 asm/disasm/unknown/roundtrip harness; integration-wise it locks opcode selection for expansion from compacted elements, with risk limited to one sample per width.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvt_z-diagnostics.s`
Negative test for predicated `fcvt`, covering bad operands, invalid width pairs, restricted predicate range, and forbidden `movprfx` adjacency. It is the main semantic checker for multiple widening/narrowing floating-point conversions exposed in the positive file.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvt_z.s`
Positive `fcvt` coverage spans three conversion directions: to half, to single, and to double. Important symbols are the `/z` restricted predicates, mixed source widths (`h/s/d`), and `CHECK-UNKNOWN`; one visible risk is the truncated final `CHECK-UNKNOWN` line (`<unknown` missing `>`), which could itself be a test-maintenance issue.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtlt_z-diagnostics.s`
Diagnostic test for `fcvtlt`, verifying only valid lane-pair widening combinations survive, with restricted-predicate enforcement and `movprfx` hazard checking. It is narrow but essential for the “lower/top half” conversion family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtlt_z.s`
Positive encoding regression for `fcvtlt` with representative `s<-h` and `d<-s` forms. Dependencies and integration follow the standard SVE2p2 MC harness; study note: compare it with `fcvtnt_z.s` to see lower-vs-top-half opcode placement.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtnt_z-diagnostics.s`
Negative test for `fcvtnt`, checking invalid widths, outright invalid operand classes, restricted predicates, and `movprfx` hazards. The distinction between “invalid element width” and “invalid operand for instruction” is the main parser behavior pinned here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtnt_z.s`
Positive coverage for `fcvtnt` across `s<-d` and `h<-s` top-half narrowing forms. It uses the usual asm/object/disasm/roundtrip checks and protects both encoder bits and pretty-printer spelling for this subset of FP conversions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtx_z-diagnostics.s`
Diagnostics for `fcvtx` verify only the valid `s<-d` form is accepted, along with restricted-predicate and `movprfx` rules. This file’s scope is intentionally small because `fcvtx` exposes a single width relation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtx_z.s`
Positive MC regression for `fcvtx z?.s, p?/z, z?.d`. It has three sample encodings and the standard feature/roundtrip checks; integration role is simple but important, since single-width opcodes are easy to regress in tablegen-generated decoder tables.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtxnt_z-diagnostics.s`
Negative counterpart for `fcvtxnt`, focusing on bad widths, restricted predicates, and movprfx unpredictability. It makes explicit that many superficially similar width pairings are rejected even when source and destination are both floating-point vectors.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtxnt_z.s`
Positive encoding test for `fcvtxnt z?.s, p?/z, z?.d`. Like `fcvtx_z.s`, it is small but it covers the top-half narrowing opcode variant, unknown decoding, and re-encoding stability.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtzs_z-diagnostics.s`
Diagnostic file for signed FP-to-int conversion `fcvtzs`, covering invalid width selections, restricted predicates, and movprfx hazards. The visible contract is that only certain same-width or widening destination forms are legal despite the common `fcvtzs` mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtzs_z.s`
Positive `fcvtzs` test spans conversions from half, single, and double sources into integer vectors of appropriate widths. It is a good study file for the opcode family because it shows several legal width relations in one place under a shared `/z` predication model.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtzu_z-diagnostics.s`
Unsigned FP-to-int diagnostic coverage for `fcvtzu`, parallel to `fcvtzs_z-diagnostics.s`. It mostly exists to lock predicate restrictions and width validation; wording changes here will directly affect the test.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtzu_z.s`
Positive MC regression for `fcvtzu` covering half/single/double source variants and integer destination widths. Integration role is to keep unsigned conversion encodings and textual spellings distinct from the signed `fcvtzs` family despite similar operand shapes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/firstp-diagnostics.s`
Negative test for `firstp`, which extracts an index/result into an `x` register from two predicates. It checks invalid predicate forms (`p15` raw, mismatched suffixes) and invalid destination register classes (`sp`, `w0`); this is more about operand typing than feature gating.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/firstp.s`
Positive encoding coverage for `firstp xD, pN, pM.{b|h|s|d}` across all element suffixes. Important visible symbols are the scalar `x` destination and unsuffixed first predicate operand; integration-wise it protects a non-vector SVE2p2 instruction path inside the MC layer.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/flogb_z-diagnostics.s`
Negative test for `flogb`, verifying allowed element widths, restricted predicates, and movprfx incompatibility. It is structurally identical to many unary `/z` FP diagnostics, which is useful when studying the common parser rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/flogb_z.s`
Positive encoding regression for unary predicated `flogb` on `.h/.s/.d`. RUN lines cover both `+sve2p2` and `+sme2p2`; study note: this file is representative of the many unary FP ops whose encodings differ mostly by opcode subfield, not operand structure.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fmmla-diagnostics.s`
Diagnostics for `fmmla` are short but specific: invalid element width and a distinct error when the instruction follows a predicated `movprfx`. That special-case movprfx rule is the main thing this file contributes beyond generic width checking.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fmmla.s`
Positive `fmmla` coverage requires both `+sve2p2` and `+f16mm`, and the expected failure string reflects both features. It validates several destination/source register numbers and shows that an unpredicated `movprfx z0, z7` before `fmmla` is legal, which is the key integration distinction from the diagnostics file.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frecpx_z-diagnostics.s`
Negative `frecpx` test for invalid widths, restricted predicate range, and movprfx unpredictability. It belongs to the unary predicated FP subset and mainly stabilizes parser semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frecpx_z.s`
Positive MC regression for `frecpx` on `.h/.s/.d` vectors under `/z` predication. The file anchors encoder bits and disassembler spelling; as with similar unary files, coverage is broad by width but shallow by register diversity.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint32x-diagnostics.s`
Negative test for `/m`-predicated `frint32x`, checking legal width classes and restricted `p0..p7` predicates. Unlike many `/z` diagnostics, it does not include movprfx failures, matching the positive file’s examples of legal movprfx use.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint32x.s`
Positive encoding test for merge-predicated `frint32x`, including legal preceding `movprfx` examples in both predicated and unpredicated forms. That makes its integration role slightly richer: it covers not just opcode bits but also accepted instruction sequencing with `/m`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint32x_z-diagnostics.s`
Diagnostic-only coverage for the `/z` form of `frint32x`, adding back the usual movprfx-unpredictable checks. It distinguishes `/z` sequencing rules from the `/m` form in the previous pair of files.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint32x_z.s`
Positive `/z`-predicated `frint32x` encoding test over `.s` and `.d`. It uses the standard SVE2p2 harness and mainly serves to keep the zeroing variant separate from the merge-predicated opcode path.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint32z-diagnostics.s`
Negative test for merge-predicated `frint32z`, limited to invalid widths and restricted predicate range. It is a small parser contract file paired with a positive file that demonstrates legal movprfx.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint32z.s`
Positive `/m`-predicated `frint32z` test with legal `movprfx` examples and normal encoding/unknown/roundtrip checks. The study point is the same structural split seen with `frint32x`: merge form can legally follow certain movprfx patterns.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint32z_z-diagnostics.s`
Diagnostic coverage for zeroing-predicated `frint32z`, including invalid widths, restricted predicates, and movprfx unpredictability. This file exists to pin the stricter sequencing rules of the `/z` variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint32z_z.s`
Positive encoding regression for `/z` `frint32z` on `.s` and `.d`. It complements `frint32z.s` by keeping the zeroing opcode and printer form separate from the merge-predicated one.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint64x-diagnostics.s`
Negative test for merge-predicated `frint64x`, validating width classes and restricted predicates. Like other `/m` variants, it omits movprfx failures because the positive file models legal composition.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint64x.s`
Positive `/m` `frint64x` encoding test, including legal preceding `movprfx` instructions and both `.s` and `.d` cases. Integration role: regression coverage for opcode bits plus accepted movprfx interaction on merge-predicated forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint64x_z-diagnostics.s`
Diagnostic counterpart for `/z` `frint64x`, reintroducing movprfx-unpredictable checks alongside width and predicate validation. It makes the `/m` vs `/z` behavioral split explicit.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint64x_z.s`
Positive encoding coverage for zeroing-predicated `frint64x`. It is a small representative test but important because its opcode differs from the merge form while the mnemonic stays the same.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint64z-diagnostics.s`
Negative test for merge-predicated `frint64z`, focused on bad widths and restricted predicates. It is minimal, relying on the positive file to demonstrate the legal `movprfx` interaction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint64z.s`
Positive `/m` `frint64z` regression including legal predicated and unpredicated `movprfx` examples. This file’s main study value is showing how merge-predicated rounding ops can compose with movprfx without being rejected.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint64z_z-diagnostics.s`
Negative coverage for `/z` `frint64z`, adding the standard movprfx hazard checks to width and predicate validation. It mirrors the established `/m` vs `/z` test pattern.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint64z_z.s`
Positive `/z` `frint64z` test with representative `.s` and `.d` encodings and unknown-decoding fallback. Integration-wise it ensures the zeroing variant is printed and decoded distinctly from merge-predicated `frint64z`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frinta_z-diagnostics.s`
Diagnostics for unary predicated `frinta`, covering invalid element widths, restricted predicates, and movprfx unpredictability. It is representative of the broader unary FP rounding family added in SVE2p2.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frinta_z.s`
Positive encoding test for `frinta` on `.h/.s/.d`. Standard asm/disasm/roundtrip coverage applies; a small visible quirk is the leading blank line before RUN comments, which is harmless but worth noting in maintenance.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frinti_z-diagnostics.s`
Negative parser test for `frinti`, structurally identical to `frinta_z-diagnostics.s` but for the `i` rounding mode. It protects operand validation and the movprfx hazard diagnostic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frinti_z.s`
Positive `frinti` encoding regression for `.h/.s/.d`. This file’s role is straightforward opcode/pretty-printer coverage inside the larger SVE2p2 unary FP rounding suite.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frintm_z-diagnostics.s`
Negative diagnostics for `frintm`, again checking element widths, restricted predicates, and movprfx incompatibility. The repeated structure is useful when studying how much of SVE2p2’s parser behavior is shared across mnemonics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frintm_z.s`
Positive MC regression for `frintm` across `.h/.s/.d` forms. It keeps the rounding-mode-specific opcode field from regressing while using the shared unary `/z` test harness.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frintn_z-diagnostics.s`
Negative test for `frintn`, focused on width, restricted predicate, and movprfx rules. Like neighboring files, it is parser-centric and fragile to message wording changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frintn_z.s`
Positive encoding file for `frintn` on half/single/double lanes. It is a standard SVE2p2 unary predicated test and mainly exists to pin the `n` rounding opcode.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frintp_z-diagnostics.s`
Diagnostics for `frintp`, again verifying width restrictions, `p0..p7` predicates, and movprfx unpredictability. Integration role is identical to the rest of the unary `/z` rounding family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frintp_z.s`
Positive test for `frintp` on `.h/.s/.d`. Its important visible configuration is the shared SVE2p2/SME2p2 feature gating and unknown-decoding fallback.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frintx_z-diagnostics.s`
Negative coverage for `frintx`, matching the unary rounding pattern: invalid widths, restricted predicates, and movprfx hazards. There is no extra sequencing nuance beyond that.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frintx_z.s`
Positive encoding regression for `frintx`. It plays the same integration role as the other unary rounding files: keep opcode bits, disassembly text, and roundtrip encoding stable for one mnemonic-specific subfield.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frintz_z-diagnostics.s`
Negative parser test for `frintz`, covering width validation, restricted predicates, and movprfx unpredictability. It is a direct sibling of `frintm/n/p/x/i/a` diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frintz_z.s`
Positive `frintz` encoding file for `.h/.s/.d` widths. The test is small but it completes the unary rounding-mode matrix and protects the zero-rounding opcode field.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fsqrt_z-diagnostics.s`
Diagnostic coverage for predicated `fsqrt`, checking width compatibility, restricted predicates, and movprfx hazards. It follows the same unary FP `/z` validation pattern as `frecpx` and the `frint*` files.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fsqrt_z.s`
Positive encoding test for predicated `fsqrt` on `.h/.s/.d`. Integration-wise it is classic MC coverage: assembler spelling, bytes, disassembler output, feature gate, and unknown fallback.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/lastp-diagnostics.s`
Negative counterpart to `firstp`, verifying invalid predicate spellings and invalid destination register classes for `lastp`. It is about operand typing and predicate syntax rather than vector encoding complexity.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/lastp.s`
Positive encoding regression for `lastp xD, pN, pM.{b|h|s|d}`. It mirrors `firstp.s`, protecting the alternate opcode while reusing the same scalar-destination and predicate-operand shape.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/rbit_z-diagnostics.s`
Diagnostic test for predicated `rbit` over `.b/.h/.s/.d`, covering restricted predicates, width mismatches, and movprfx hazards. A visible risk is the malformed first line comment (`/ RUN` instead of `// RUN`), which may weaken test execution if not corrected elsewhere.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/rbit_z.s`
Positive encoding test for `rbit` across all integer widths under `/z` predication. It uses the standard SVE2p2 harness and is useful as a study anchor for byte/half/word/dword opcode-field changes within one mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/revb_z-diagnostics.s`
Negative test for `revb`, focused on predicate restrictions, allowed element widths (`.h/.s/.d` only here), and movprfx unpredictability. It complements the positive file’s narrower legal width set.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/revb_z.s`
Positive encoding regression for `revb` on `.h/.s/.d`. Integration role is to pin the byte-reversal opcode family under predicated vector form and verify feature-disabled decode fallback.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/revd_z-diagnostics.s`
Diagnostic file for `revd`, whose legal shape is `z?.q, p?/z, z?.q`. It rejects non-`q` widths, restricted-predicate violations, and post-`movprfx` use; this makes the lane-size contract very explicit.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/revd_z.s`
Positive MC test for `revd z?.q, p?/z, z?.q`. The file is intentionally tiny because only one width is legal; its main value is preserving encoder/decoder support for the `q`-element reversal form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/revh_z-diagnostics.s`
Negative test for `revh`, showing only `.s` and `.d` are legal and enforcing `p0..p7` plus movprfx hazards. The file also has extra blank-line formatting, but the substantive contract is clear.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/revh_z.s`
Positive encoding regression for `revh` on `.s` and `.d`. It follows the usual SVE2p2 harness and mainly protects another member of the predicated byte-order-reversal family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/revw_z-diagnostics.s`
Diagnostics for `revw`, where only `.d` is legal. It checks predicate restriction, rejects all other widths, and validates the usual movprfx-unpredictable rule for `/z` operations.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/revw_z.s`
Positive test for `revw z?.d, p?/z, z?.d`. This is a single-width opcode file whose purpose is mostly to keep the assembler/disassembler table entry from regressing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/scvtf_z-diagnostics.s`
Negative diagnostics for signed int-to-float `scvtf`, covering invalid width combinations, restricted predicates, and movprfx hazards. It pins the semantic conversion lattice for this mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/scvtf_z.s`
Positive `scvtf` coverage spans conversions to half, single, and double. Important symbols are the `/z` predicates and mixed integer source widths; integration role is to distinguish signed integer conversion encodings from nearby unsigned and FP-conversion families.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/sqabs_z-diagnostics.s`
Negative parser coverage for predicated saturating absolute `sqabs`, checking width matches, restricted predicates, and movprfx hazards. It is one of the simpler integer unary SVE2p2 additions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/sqabs_z.s`
Positive encoding test for `sqabs` across `.b/.h/.s/.d`. It uses the normal asm/disasm/roundtrip harness and protects opcode bytes plus printer spelling for the saturating absolute variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/sqneg_z-diagnostics.s`
Negative test for predicated saturating negate `sqneg`, parallel to `sqabs_z-diagnostics.s`. It mainly exists to lock validation and sequencing rules around a closely related opcode.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/sqneg_z.s`
Positive MC regression for `sqneg` over all integer widths. Study it with `sqabs_z.s`: the operand shape is identical and only the opcode subfield changes, which is exactly what this file guards.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/ucvtf_z-diagnostics.s`
Negative diagnostics for unsigned int-to-float `ucvtf`, covering invalid width combinations, restricted predicates, and movprfx hazards. It is the unsigned mirror of `scvtf_z-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/ucvtf_z.s`
Positive `ucvtf` encoding file spanning conversions to half, single, and double. Integration role is to preserve the unsigned conversion opcode family and keep it distinct from `scvtf` despite almost identical operand forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/unary_arithmetic_predicated_z-diagnotics.s`
Large negative matrix for many unary predicated ops: `abs`, `cls`, `clz`, `cnot`, `cnt`, `fabs`, `fneg`, `neg`, `not`, `sxtb/h/w`, and `uxtb/h/w`. It centralizes width checks, restricted `p0..p7` enforcement, and movprfx-unpredictable diagnostics; risk is maintenance brittleness and the visible filename typo `diagnotics`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/unary_arithmetic_predicated_z.s`
Positive matrix for the same unary predicated arithmetic/bit-manipulation family. The file is valuable as a compact encoding atlas: each mnemonic uses the same `/z` operand shape, so the main study point is how opcode subfields change across integer, floating, and sign/zero-extension operations.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/urecpe_z-diagnostics.s`
Negative diagnostics for unsigned reciprocal estimate `urecpe`, checking that only `.s` is legal, predicates stay in `p0..p7`, and movprfx is rejected. This is a narrow but clear semantic contract.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/urecpe_z.s`
Positive encoding regression for `urecpe z?.s, p?/z, z?.s`. It is a single-width unary integer-ish estimate op, so the file’s role is mostly to ensure the MC tables expose it under the right feature gate.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/ursqrte_z-diagnostics.s`
Negative counterpart for `ursqrte`, again restricting legal widths to `.s`, enforcing `p0..p7`, and checking movprfx unpredictability. It follows the same validation model as `urecpe_z-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/ursqrte_z.s`
Positive encoding test for `ursqrte z?.s, p?/z, z?.s`. Dependencies and integration match `urecpe_z.s`; study note: the two files are a good pair for spotting opcode differences under an otherwise identical operand schema.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/arithmetic-diagnostics.s`
Negative SVE2p3 arithmetic coverage for `addqp`, `addsubp`, `sabal`, `uabal`, and merge-predicated `subp`. It validates width lattices, restricted predicate use on `subp`, destination/source register aliasing (`operand must match destination register`), and movprfx hazards for `addqp`/`addsubp`; as a study file, it is the first visible SVE2p3 parser contract in this prompt and shows the same exact-diagnostic style used throughout earlier SVE2p1/p2 tests.
