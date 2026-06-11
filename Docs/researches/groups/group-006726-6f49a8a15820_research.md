## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uvdot-diagnostics.s`
Negative parser test for SME2 `uvdot`, driven by `not llvm-mc ... -mattr=+sme2 | FileCheck`. It exercises index bounds, `w8..w11` tile selector restrictions, matrix suffix checks (`za.s` vs `za.d`/`za.b`), vector-list shape rules for `vgx2`/`vgx4`, and lane bounds for `.h`/`.b` forms. Dependency surface is the AArch64 SME2 assembler diagnostic machinery; risk is high brittleness because every `CHECK` locks exact wording and even one typo or wording cleanup in diagnostics will fail the test. Study note: this file is effectively the operand-validation spec for `uvdot` forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uvdot.s`
Positive encode/decode round-trip coverage for many `uvdot` variants, including `za.s` with halfword or byte inputs and `za.d` forms gated by `+sme2,+sme-i16i64`. Important configuration is the five-way harness: assembly encoding check, feature-missing error check, objdump disassembly check, unknown-instruction check when `-sme2`, and binary re-disassembly from extracted encodings. Integration role is regression coverage for the MC assembler, disassembler, and feature gating; main risk is accidental gaps despite many cases because the file is example-heavy rather than schema-driven.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uzp-diagnostics.s`
Negative tests for SME2 `uzp` list forms. The file focuses almost entirely on vector-list invariants: exact list length, consecutive-register layout, first-register alignment for 2-wide and 4-wide groups, and matching element types. It depends on assembler operand parsing rather than encoding logic; study note: compare this with `zip-diagnostics.s`, since both model the same list-validation framework with different mnemonics.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uzp.s`
Positive MC tests for SME2 `uzp`, covering two-register destination lists fed by two vectors and four-register list-to-list forms across `.b/.h/.s/.d/.q`. Important symbols are the `CHECK-INST`, `CHECK-ENCODING`, `CHECK-ERROR`, and `CHECK-UNKNOWN` prefixes, which verify normalized pretty-printing and exact bytes. Integration role is to pin the opcode space and syntax normalization for `uzp`; risk is silent duplication because many lines differ only in register numbers and element suffix.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/zero.s`
Single-instruction smoke test for SME2 `zero {zt0}`. The harness validates encoding, disassembly, feature-required error, and fallback `<unknown>` decoding when SME2 is disabled. Its integration role is narrow but important: it proves the `zt0` tile-zeroing mnemonic is wired end-to-end in MC. Risk is low coverage depth because only one legal form is exercised.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/zip-diagnostics.s`
Negative parser coverage for SME2 `zip`. Like `uzp-diagnostics.s`, it validates list arity, alignment, consecutive-register requirements, and matching element types, but also distinguishes 2-vector and 4-vector destination-list expectations by mnemonic form. Study note: the final two cases are useful because they show the parser differentiates “wrong start alignment” from generic invalid-list failures.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/zip.s`
Positive encoder/disassembler test matrix for SME2 `zip`, spanning `.b/.h/.s/.d/.q`, pair-destination forms, and 4-register list-to-list forms. The file’s normalization checks show LLVM prints canonical list syntax even if the input used slightly different spacing or brace formatting. Integration role is identical to `uzp.s` but for the `zip` opcode family; risk is maintenance churn because the file is long and highly repetitive.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/directive-arch-negative.s`
Directive-level negative test for `.arch` feature toggling. It verifies that enabling `sme2p1`, `sve-b16b16`, `sme-b16b16`, or `sve-aes2` and then disabling the relevant feature with `+no...` causes later instructions (`sqcvt`, `bfclamp`, `bfadd`, `aesdimc`) to fail with the expected feature requirement. Integration role is assembler feature-state validation rather than instruction encoding; risk is dependency on exact feature-implication rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/directive-arch.s`
Positive companion to the previous file, validating that `.arch` enables the right extension sets and implications. Key study point is the comment “SME2p1 should imply SME2”, then the successful use of `sqcvt`; the file also checks mixed feature bundles for `bfclamp` and `aesdimc`. This integrates `.arch` parsing with feature propagation logic and instruction availability.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/directive-arch_extension-negative.s`
Negative tests for incremental `.arch_extension` toggling. It proves that `nosme2`, `nosve-b16b16`, `nosme-b16b16`, and `nossve-aes` actually revoke instruction availability after prior enables, with slightly different expected error text for `aesdimc` (“sve or ssve-aes”). Risk is brittleness around exact feature-diagnostic phrasing, especially where multiple features can satisfy one instruction.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/directive-arch_extension.s`
Positive `.arch_extension` enablement coverage. It shows piecemeal extension activation is enough for `sqcvt`, `bfclamp`, `bfadd`, and `aesdimc`, and it also checks normalized pretty-printing for `bfadd`’s implicit `vgx2` form. Integration role is feature-control regression coverage at the directive layer, separate from `-mattr` command-line handling.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fadd-diagnostics.s`
Negative parser test for SME2p1 `fadd` tile-accumulate forms, run with `+sme-f16f16`. It checks matrix suffix legality, `w8..w11` tile selectors, index bounds `[0,7]`, and list-shape rules for `vgx2` versus `vgx4`. Study note: the first failure intentionally demonstrates that an apparently “out-of-range offset” case is preempted by an earlier suffix-validation error.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fadd.s`
Large positive test matrix for `fadd` across `vgx2` and `vgx4` halfword-tile forms, accepted under either `+sme-f16f16` or `+sme-f8f16`. Important configuration is that the unknown check disables `sme2p1`, while the feature-required error mentions both acceptable feature sets. Integration role is encoder/disassembler regression coverage for floating accumulate tile ops; risk is that only `.h` destination forms visible here are covered.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fcvt-diagnostics.s`
Negative tests for bidirectional `fcvt` forms between `z?.h` and 2-register `.s` lists. It validates list length/alignment and element-width legality, and distinguishes generic invalid operands from the more specific “invalid element width” for `{z0.s-z1.s}, z0.s`. Study note: this file documents both source-to-list and list-to-destination spellings accepted by the instruction family.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fcvt.s`
Positive MC test for `fcvt {zX.s,zY.s}, zN.h` under `+sme-f16f16`. It is small but hits canonical formatting, exact encodings, feature-required errors, unknown disassembly when `-sme2p1`, and round-trip disassembly from raw encodings. Integration role is narrow opcode coverage for the widening convert form.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fcvtl-diagnostics.s`
Negative validation for `fcvtl`, focusing on destination list shape and source element width. Important failure modes are “vector register expected” when the operand classes are swapped and “invalid element width” when the scalar source uses `.s` instead of `.h`. Risk is again exact diagnostic-string coupling.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fcvtl.s`
Positive coverage for `fcvtl {zX.s,zY.s}, zN.h`, the opcode paired with `fcvt` but encoded distinctly. Dependencies and harness match the other MC tests: assembler, objdump, feature gating, and round-trip disassembly. Study note: comparing encodings with `fcvt.s` shows the operation bit toggled between the two related instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmla-diagnostics.s`
Comprehensive negative test for SME2p1 `fmla` across three operand families: single-vector, indexed-vector, and vector-list-by-vector-list forms. It covers list shape, restricted source vector range `z0.h..z15.h` for certain forms, `w8..w11` selector registers, selector immediates `[0,7]`, matrix suffix rules, and lane bounds `[0,7]`. Integration role is strong operand-parser regression coverage; study note: this is one of the clearest files for understanding how SME2p1 overloads one mnemonic across multiple operand classes.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmla.s`
Very broad positive encode/decode test for `fmla`, covering scalar-vector, indexed-lane, and vector-list pair forms, each in `vgx2` and `vgx4` variants. Important symbols are the many normalized pretty-printed forms, including wraparound register lists like `{ z31.h, z0.h }`, which verify parser acceptance of architectural list semantics. Integration role is end-to-end MC coverage for one of the densest SME2p1 opcode families; main risk is readability and maintenance because the file is exhaustive but repetitive.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmls-diagnostics.s`
Negative twin of `fmla-diagnostics.s` for subtracting multiply-accumulate. The validation axes are the same: list size/alignment, restricted indexed-vector registers, selector register range, selector immediates, suffix legality, and lane bounds. Study note: it exists separately because `fmls` has different opcode bits even though the parser contract is nearly identical.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmls.s`
Positive coverage for `fmls`, mirroring `fmla.s` across the same operand shapes and `vgx2`/`vgx4` forms. The integration role is to pin the distinct encoding patterns for subtracting fused operations while reusing the same assembler grammar. Risk is duplicated maintenance effort across `fmla.s` and `fmls.s`; a bug fixed in one test pattern could be missed in the other.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmopa-diagnostics.s`
Negative parser tests for `fmopa za?.h, p?/m, p?/m, z?.h, z?.h`. It enforces predicate restrictions to unsuffixed `p0..p7`, a valid matrix destination (`za0.h`/`za1.h` in visible cases), and matching `.h` element widths on source vectors. Integration role is operand-class validation for predicate-controlled outer-product accumulate instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmopa.s`
Positive encoding/disassembly coverage for half-precision `fmopa` under `+sme-f16f16`. Key symbols are the matrix operands `za0.h`/`za1.h`, two masking predicates, and unrestricted `z` sources; the file uses varied predicate combinations and register numbers to spread coverage across opcode fields. Risk is that only `.h` element type is shown, so any future `.s`/other variants would need separate tests.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmops-diagnostics.s`
Negative parser coverage for `fmops`, structurally identical to `fmopa-diagnostics.s`. It verifies the same predicate-register restrictions, matrix operand validity, and source element-width matching, but for the subtracting/signed opcode family. Study note: this file is mostly a guard against accidental parser divergence between `fmopa` and `fmops`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmops.s`
Positive MC test matrix for `fmops`, mirroring `fmopa.s` with distinct encodings. It validates pretty-print normalization, exact bytes, feature-required failure text, unknown decoding when `-sme2p1`, and round-trip disassembly. Integration role is opcode-level regression coverage for predicate-controlled outer-product subtract operations.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fsub-diagnostics.s`
Negative validation for `fsub` tile update forms. It checks the same operand families as `fadd-diagnostics.s`: legal matrix suffixes, selector register range, immediate offset bounds, and `vgx2`/`vgx4` vector-list shape constraints. Risk is overlapping failure precedence: some cases labeled as offset tests actually confirm suffix-validation ordering first.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fsub.s`
Positive encode/decode coverage for `fsub`, accepted with either `+sme-f16f16` or `+sme-f8f16`. The file spans many register/immediate combinations for both `vgx2` and `vgx4`, plus canonical omission of explicit `vgx` in some source syntax while `CHECK-INST` prints it back. Integration role is regression coverage for subtract tile-update instructions alongside `fadd.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/luti2-diagnostics.s`
Negative tests for SME2p1 `luti2`, focused on lane bounds and vector-list shape. The visible legal families imply 2-vector and 4-vector destination lists over `.h` and `.b`, with lane ranges `[0,7]` for 2-vector forms and `[0,3]` for 4-vector forms; invalid `.d` suffix use is also rejected. Study note: the duplicated lane-range cases reflect separate `.h` and `.b` parser paths.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/luti2.s`
Positive tests for `luti2` using `zt0` as the lookup-table source and `.h`/`.b` vector-list destinations of width 2 or 4. The harness includes `--no-print-imm-hex` on objdump, suggesting disassembly stability for decimal immediates matters here. Integration role is end-to-end coverage of new SME2p1 table-lookup tile instructions; risk is that only `zt0` is visible, so table-register variation is not exercised.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/luti4-diagnostics.s`
Negative validation for `luti4`, analogous to `luti2-diagnostics.s` but with tighter lane bounds: `[0,3]` on 2-vector forms and `[0,1]` on 4-vector forms. It also checks the 4-register destination-list alignment rule with `{z1.s-z4.s}`. Integration role is parser regression coverage for the stricter lookup-width variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/luti4.s`
Positive MC coverage for `luti4` with `.h` and `.b` destinations, both 2-vector and 4-vector grouped forms. Important configuration is the same five-stage harness as other instruction tests, proving assembler, encoder, disassembler, and feature gating all agree on syntax and bytes. Study note: comparing this with `luti2.s` highlights how only opcode bits and legal lane ranges differ.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/movaz-diagnostics.s`
Large negative test suite for `movaz`, covering both tile-to-vector-list and tile-to-single-vector extraction forms. It validates complex immediate syntax like `w12, 0:1`/`0:3`, scalar immediate bounds by element width, selector register range `w12..w15`, matrix operand family constraints (`za?h`/`za?v` with matching element kinds), and rejection of `vgx` suffixes on tile-to-vector syntax. This is one of the most specification-heavy files in the set; risk is very high brittleness because the expected error messages are long and specialized.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/movaz.s`
Exhaustive positive coverage for `movaz`, spanning tile-to-vector-list moves from `za.d` with `vgx2`/`vgx4`, and scalar/vector extraction from `za?h`/`za?v` in `.q/.d/.s/.h/.b` forms. Important symbols/configuration are the implicit/explicit `vgx` normalization, the split horizontal/vertical tile banks (`h` vs `v`), and selector register space `w12..w15`; the test also checks unknown decoding when `-sme2p1`. Integration role is major ABI-relevant MC coverage because these encodings map directly to tile register extraction semantics; study note: use this file as the best visible reference for how LLVM prints and encodes `movaz` operand families.
