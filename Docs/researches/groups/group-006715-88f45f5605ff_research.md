## `sources/llvm-project/llvm/test/MC/AArch64/SME2/add.s`
Positive MC coverage for SME2 `add`, driven by `llvm-mc`/`llvm-objdump`/`FileCheck` with `+sme2,+sme-i16i64`; it checks encode, disassemble, round-trip decode, required-feature errors, and `<unknown>` output when `sme2` is disabled. The file exercises many operand families visible in the source: tuple adds on `{z*.b/h/s/d}`, `za.s`/`za.d` matrix forms, `vgx2`/`vgx4`, scalar RHS, tuple RHS, lane-list aliases, and wraparound lists like `{z31, z0}`; risk is mainly the huge repetitive table and a few malformed inline bit comments, which make manual auditing error-prone.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfadd-diagnostics.s`
Negative parser/diagnostic coverage for `bfadd` under `+sme-b16b16`, anchored with `[[ @LINE-1 ]]` checks against exact assembler messages. It validates index ranges `[0,7]`, selector-register range `[w8,w11]`, vector-list size/alignment for `vgx2` and `vgx4`, and suffix compatibility; the main risk is brittleness to wording changes in diagnostics rather than opcode changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfadd.s`
Positive encoding/disassembly tests for `bfadd` with `+sme-b16b16`, using the standard LLVM MC round-trip harness and `<unknown>` fallback when `sme2` is masked out. Visible coverage focuses on `za.h` destinations with `vgx2` and `vgx4` source lists plus canonical spellings with and without explicit `vgx*`; study note: this is a compact opcode smoke test, but the repetitive table and a few comment-format inconsistencies are maintenance risks.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfclamp-diagnostics.s`
Negative tests for `bfclamp` under `+sme2,+sve-b16b16`, checking vector-list legality for 2- and 4-register tuples and operand-width rules for the scalar clamp inputs. Its integration role is to pin down parser behavior for list cardinality/alignment and `.h`-typed operands; risk is exact-text coupling to diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfclamp.s`
Positive tests for `bfclamp` with `+sme2,+sve-b16b16`, covering pair and quad destination lists plus two scalar `.h` operands, and validating encoding, canonical disassembly, feature gating, and unknown-op fallback. Study note: the visible operand shape is simple, so this file is mainly an opcode/pretty-printer regression check rather than broad parser coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfcvt-diagnostics.s`
Negative tests for `bfcvt`, verifying that the source must be a 2-register `.s` list starting on the required alignment and the destination must be `.h`. The file’s value is in pinning exact diagnostic behavior for bad list sizes and suffix mismatches; risk is limited coverage outside those parser checks.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfcvt.s`
Positive `bfcvt` encode/disassemble coverage under `+sme2`, using four representative register combinations from low to high registers. Integration-wise this is a focused opcode smoke test for the assembler/disassembler path; risk is that operand-space coverage is intentionally sparse.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfcvtn-diagnostics.s`
Negative tests for `bfcvtn`, mirroring `bfcvt` by checking 2-register `.s` source lists, aligned starting registers, and `.h` destinations. One visible study note is a likely copy/paste issue in `CHECK-NEXT` (`fcvtn` instead of `bfcvtn`), which does not change the goal but can confuse future maintainers.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfcvtn.s`
Positive `bfcvtn` coverage under `+sme2`, again using the standard encode/disassemble/round-trip harness with four representative register selections. Its integration role is to keep the narrowing variant’s opcode and pretty-printer distinct from `bfcvt`; risk is narrow coverage beyond register-number variation.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfdot-diagnostics.s`
Negative tests for `bfdot`, covering invalid tuple lengths/alignment for `vgx2` and `vgx4`, restricted single-vector registers (`z0.h..z15.h`), selector register range `[w8,w11]`, selector immediates `[0,7]`, required matrix suffix `.s`, and lane range `[0,3]`. This is strong parser-shape coverage, but it is tightly coupled to exact diagnostic wording and the distinction between scalar, indexed, and tuple RHS forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfdot.s`
Large positive regression suite for `bfdot` under `+sme2`, verifying encode/disassemble/round-trip behavior across `za.s` with `vgx2` and `vgx4`, plain scalar RHS, indexed-lane RHS, tuple RHS, alias spellings, and wraparound register lists. It is clearly an integration stress file for MC/objdump pretty-printing and opcode selection; the main risks are copy/paste drift, manual encoding-comment mistakes, and the difficulty of auditing such a dense table.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmax-diagnostics.s`
Negative parser tests for `bfmax` with `+sme2,+sve-b16b16`, checking 2- and 4-register tuple validity, alignment of the first tuple register, restricted scalar register use (`z0.h..z15.h`), and suffix consistency across operands. The test is valuable because it pins the exact tuple-validation behavior reused by related BF min/max instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmax.s`
Positive `bfmax` coverage under `+sme2,+sve-b16b16`, with pair and quad tuple destinations and both scalar-third-operand and tuple-third-operand forms. The file’s integration role is opcode and canonical-disassembly validation for all visible operand shapes; risk is repetitive data that can hide copy/paste errors.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmaxnm-diagnostics.s`
Negative diagnostics for `bfmaxnm`, structurally mirroring `bfmax-diagnostics.s` for tuple legality, restricted scalar registers, and suffix matching. Study note: this shows the parser shape is shared with `bfmax`, so the file mainly protects mnemonic-specific routing and exact message stability.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmaxnm.s`
Positive tests for `bfmaxnm`, using the same harness and operand families as `bfmax.s` but different opcode selector bits in the checked encodings. Its role is to ensure encoding/printing stays distinct from `bfmax`; risk is mostly duplication-driven maintenance drift.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmin-diagnostics.s`
Negative parser coverage for `bfmin`, again enforcing tuple size/alignment rules, restricted scalar registers, and suffix consistency under `+sme2,+sve-b16b16`. The diagnostics are exact-string checked, so wording or punctuation adjustments in the assembler will require synchronized updates here.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmin.s`
Positive `bfmin` encode/disassemble tests, covering pair and quad tuple forms plus scalar and tuple third operands, with feature-gating and unknown-op checks. The integration role matches `bfmax.s`: keep assembler, disassembler, and opcode tables aligned across the visible operand families.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfminnm-diagnostics.s`
Negative tests for `bfminnm`, mirroring the `bfmin` diagnostics on tuple legality, restricted scalar operands, and mismatched suffix handling. Study note: together with the `bfmax*` files, this subset documents a highly regular family of BF tuple instructions whose main differences are mnemonic and opcode bits, not parser shape.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfminnm.s`
Positive `bfminnm` coverage under `+sme2,+sve-b16b16`, with the usual encode/disassemble/round-trip harness over pair and quad tuple forms. It is primarily a mnemonic/opcode regression test; the visible risk is the same as the other BF min/max files: repetitive tables are easy to desynchronize.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmla-diagnostics.s`
Negative diagnostics for `bfmla` with `+sme-b16b16`, covering illegal tuple sizes and alignments, restricted RHS registers (`z0.h..z15.h`), selector register range `[w8,w11]`, selector offsets `[0,7]`, required matrix suffix `.h`, and lane range `[0,7]`. This file is important because `bfmla` has several RHS shapes in the visible source (plain vector, indexed lane, tuple), and the test locks down failure modes for each.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmla.s`
Extensive positive coverage for `bfmla` under `+sme-b16b16`, spanning `za.h` destinations with `vgx2`/`vgx4`, plain RHS vectors, indexed lanes, tuple RHS operands, canonical alias spellings, and wraparound tuples, all exercised through encode/disassemble/round-trip and unknown-op checks. It clearly serves as a heavy MC integration matrix; risks are the large repetitive table, several punctuation anomalies in inline binary comments, and the resulting difficulty of manual review.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmlal-diagnostics.s`
Negative tests for `bfmlal` under `+sme2`, focused on the slice-style matrix selector syntax `wN, a:b`, tuple legality, restricted indexed registers (`z0.h..z15.h`), selector register range `[w8,w11]`, selector-slice shape constraints, required `.s` matrix suffix, and lane range `[0,7]`. Its integration role is notable because it validates a different selector grammar than the other files, and the exact diagnostic text for bad `immf:imml` pairs is part of the contract being tested.
