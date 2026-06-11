## `sources/llvm-project/llvm/test/MC/AArch64/SME2/mova-diagnostics.s`
- Purpose: negative assembler test for SME2 `mova`/`mov` tile-vector transfer syntax, focused on parser and operand-validation diagnostics rather than encoding.
- Important symbols/configuration: single `RUN` line uses `not llvm-mc -triple=aarch64 -show-encoding -mattr=+sme2` and `FileCheck`; `CHECK`, `CHECK-NEXT`, and `CHECK-NOT` assert exact error text and ensure only one diagnostic per bad line.
- Dependencies: LLVM MC AArch64 SME2 parser/diagnostic paths, especially validation of SVE vector lists, ZA tile slice syntax (`za*h`, `za*v`, bare `za.d[...]`), element suffix matching, index-range forms like `0:1`, and rejection of `vgx2`/`vgx4` where not allowed.
- Integration role: complements `mova.s` by pinning failure behavior for malformed multi-vector sequences, bad select offsets, mismatched suffixes, inconsistent operand directions, and illegal VG suffix usage.
- Risks/study notes: diagnostics are string-fragile, so wording changes in the backend will break tests; useful study anchors are the operand classes implied here: consecutive vector-list size/alignment rules, ZA slice kind/suffix agreement, and the special-case rule that tile-to-vector/vector-to-tile forms reject explicit VG suffixes.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/mova.s`
- Purpose: large conformance matrix for valid SME2 `mova` plus alias `mov`, covering assembly, disassembly, object emission, unknown-instruction fallback without SME2, and encoding round-trip.
- Important symbols/configuration: multiple `RUN` lines invoke `llvm-mc`, `llvm-objdump`, `sed`, and `FileCheck` with `CHECK-ENCODING`, `CHECK-INST`, `CHECK-ERROR`, and `CHECK-UNKNOWN`; every case embeds the expected 32-bit bit pattern as a comment and the byte encoding in `CHECK-ENCODING`.
- Dependencies: AArch64 SME2 instruction definitions for ZA horizontal/vertical slices (`za0h`, `za1v`, etc.), bare `za.d[wN, imm, vgx2/vgx4]`, element widths `.b/.h/.s/.d`, 2-register and 4-register vector lists, and canonicalization of `mova` to printed `mov`.
- Integration role: this is effectively the executable spec for the assembler/disassembler surface of SME2 move-between-ZA-and-Z-register operations, including both directions, alias handling, omitted default VG syntax, and slice/index encoding coverage across representative registers and offsets.
- Risks: the file is exhaustive but mechanically repetitive, so review/maintenance errors are easy; one wrong byte or canonical spelling breaks a test far from the semantic bug. It also relies on exact disassembler pretty-printing, not just opcode acceptance.
- Study notes: read it by families rather than linearly: 2-vector slice moves, 4-vector slice moves, bare `za.d[...]` forms with `vgx2` and `vgx4`, then the reverse direction. The comments let you infer which opcode bits encode width, ZA orientation, direction, vector-count, and slice/index fields.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/movt-diagnostics.s`
- Purpose: negative test for SME2 `movt`, validating indexed access into `zt0` and rejecting noncanonical tuple-register syntax.
- Important symbols/configuration: the `RUN` line is the standard `not llvm-mc ... -mattr=+sme2 | FileCheck`; checks assert the specific index constraint text “multiple of 8 in range [0, 56]” and the parser error for `zt1`.
- Dependencies: SME2 parser support for `movt xN, zt0[idx]` and `movt zt0[idx], xN`, especially tuple-register recognition and immediate-range checking.
- Integration role: guards the front-end contract for the tiled tuple register operand, ensuring only `zt0` is accepted and only legal byte offsets are parsed.
- Risks/study notes: this is narrow but important because `zt0` is syntactically unusual; the test suggests the parser treats invalid tuple names as tokenization/grammar failures rather than semantic operand mismatches.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/movt.s`
- Purpose: positive encoding/disassembly test for `movt` in both directions between general-purpose `x` registers and `zt0[index]`.
- Important symbols/configuration: same multi-stage `RUN` pattern as other positive MC tests; cases cover low/high GPRs plus `xzr`, and tuple indices `0`, `40`, `48`, `56`, with exact encodings and unknown-op fallback checks.
- Dependencies: SME2 AArch64 MC support for `movt`, tuple register `zt0`, the fixed index granularity of 8, and object/disassembler pipelines.
- Integration role: defines the accepted printed syntax and opcode bytes for `movt`, and verifies the assembler/disassembler round-trip under SME2 gating.
- Risks: coverage is directional but not exhaustive across all legal indices/registers; however, it samples the index field well enough to catch bit-placement regressions.
- Study notes: compare paired load/store-style forms (`x <- zt0[idx]` vs `zt0[idx] <- x`) to see that the major opcode changes while register/index field placement stays aligned.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sclamp-diagnostics.s`
- Purpose: negative test for SME2 `sclamp`, focused on vector-list validation and suffix/element-width consistency.
- Important symbols/configuration: `not llvm-mc ... -mattr=+sme2` plus `FileCheck`; cases distinguish generic invalid operand failures from the more specific “first vector is a multiple of 2” vector-list diagnostic and “invalid element width”.
- Dependencies: parser/validator support for `sclamp` with 2-register vector lists and scalar vector operands of matching element type.
- Integration role: covers failure modes not visible in the positive file, especially malformed destination lists and mixed suffixes across operands.
- Risks/study notes: diagnostic specificity is inconsistent by case, implying some failures happen in generic operand matching before dedicated list validation; that can matter when changing matcher order.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sclamp.s`
- Purpose: positive MC test for SME2 `sclamp`, checking encodings for signed clamp across `.b/.h/.s/.d` and both 2-vector and 4-vector destination-list forms.
- Important symbols/configuration: standard encode/disassemble/object/unknown/round-trip `RUN` stack; each instruction includes expected bytes and normalized disassembly text.
- Dependencies: SME2 instruction definitions for `sclamp`, vector-list operand classes, element-width-specific encodings, and disassembler formatting of list syntax.
- Integration role: validates that the assembler accepts all supported destination list widths and element sizes, and that the disassembler reconstructs canonical list formatting.
- Risks: only representative register combinations are sampled; boundary behavior like invalid lane counts or aliasing is deferred to diagnostics. Because `.b/.h/.s/.d` are all present, backend bitfield mistakes by width are likely to be caught.
- Study notes: the file is structured by element width first, then list size. Comparing the 2-vector and 4-vector groups is a good way to identify the extra list-size control bit(s) in the encoding.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/scvtf-diagnostics.s`
- Purpose: negative test for SME2 multi-vector integer-to-float conversion `scvtf`, concentrating on mismatched vector-list shape and suffix compatibility.
- Important symbols/configuration: one `RUN` line with `not llvm-mc`; checks cover “invalid number of vectors”, the stricter aligned 2-vector-list rule, and generic operand rejection for `.h` source lists against `.s` destinations.
- Dependencies: operand matching for paired vector-list source/destination operands, including list cardinality and matching element types.
- Integration role: protects parser semantics for list-to-list conversions, especially that both sides must have the same valid vector grouping.
- Risks/study notes: the mixture of “invalid number of vectors” and “invalid operand” shows validation likely happens in stages; backend refactors that reorder these stages can break diagnostics even if semantics remain correct.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/scvtf.s`
- Purpose: positive encoding/disassembly coverage for SME2 `scvtf` from SVE integer vectors to SVE floating-point vectors, in 2-vector and 4-vector list forms.
- Important symbols/configuration: standard positive MC harness with encoding, disassembly, non-SME2 rejection, unknown-op checks, and encode/decode round-trip; all visible cases are `.s`-typed lists.
- Dependencies: SME2 opcode definitions for `scvtf` list forms, list-register encodings, and disassembler pretty-printing for brace ranges and comma forms.
- Integration role: verifies the backend accepts canonical list-to-list conversion syntax and emits stable textual form across assembler and objdump.
- Risks: visible coverage is only for `.s`; if other widths exist elsewhere, this file does not protect them. It is also narrower than `mova.s`, so omissions in uncommon register/list combinations would not be caught here.
- Study notes: the main distinction to learn is the encoding difference between `{z0.s, z1.s}` style and `{z0.s - z3.s}` style; the source and destination lists otherwise move in lockstep.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sdot-diagnostics.s`
- Purpose: partial negative test for SME2 `sdot`, aimed at operand-range validation for ZA select registers, slice offsets, lane indices, and restricted source vector registers.
- Important symbols/configuration: `not llvm-mc ... -mattr=+sme2` plus `FileCheck`; diagnostics assert specific range messages for `w8..w11`, select-offset immediates `[0,7]`, lane `[0,3]`, and restricted third operand register `z0.h..z15.h`.
- Dependencies: SME2 `sdot` parsing for ZA accumulation form `za.s[wN, imm, vgx2/vgx4], {z...}, zM.h[lane]`, including special restricted-register classes and lane-size-aware bounds.
- Integration role: this file documents the operand contract for the matrix dot-product form even without showing any valid encodings; it is especially useful for understanding assembler-side semantic checks on compound operands.
- Risks/study notes: because only diagnostics are visible here, positive coverage must live elsewhere; from this partial view, the key rules are that select-register range depends on form, lane bounds depend on `.h`, and the element source register is constrained to the low half of the Z register file.
