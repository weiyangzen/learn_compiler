## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmlal.s`
Positive assembler/disassembler coverage for `bfmlal` under `+sme2`. It exercises many operand shapes: plain vector operands, indexed lanes, `vgx2`/`vgx4` grouped lists, and list-vs-list forms; aliases like `{z0.h - z1.h}` are checked to canonicalize to explicit lists in `CHECK-INST`. Dependencies are the standard LLVM MC test pipeline (`llvm-mc`, `llvm-objdump`, `FileCheck`, `sed`) plus feature gating via `-mattr=+sme2`; the `CHECK-UNKNOWN` path verifies decoding failure when SME2 is disabled. Main risk surface is encoding drift across many similar forms and alias canonicalization regressions; study note: this file is effectively the operand/encoding matrix for BF16 matrix long-accumulate into `za.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmls-diagnostics.s`
Negative tests for `bfmls` with `+sme-b16b16`, focused on parser/validator diagnostics rather than encodings. Important constraints made explicit are vector-list cardinality/alignment, restricted source register range (`z0.h..z15.h`) for indexed/single-vector forms, `w8..w11` tile select registers, immediate range `[0,7]`, matrix suffix `.h`, and lane range `[0,7]`. Integration role is to lock exact diagnostic wording and line association through `FileCheck`. Risk is brittle wording dependence: parser improvements can require mass updates even if semantics are unchanged.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmls.s`
Positive encoding/round-trip coverage for `bfmls` gated by `+sme-b16b16`. It covers `vgx2`/`vgx4`, vector-list aliases, indexed-lane forms, and list-to-list forms, with `CHECK-INST` enforcing canonical pretty-printing and `CHECK-ENCODING` pinning byte sequences. Dependencies and integration match the standard MC/object/disassembly loop, including an explicit “feature missing” error and “unknown” decode when SME2 is disabled. Study note: compared with `bfmlal*`, this family accumulates into `za.h` and is feature-gated by the BF16B16 SME extension rather than generic SME2.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmlsl-diagnostics.s`
Negative validation for `bfmlsl` under `+sme2`. The file codifies rules for `za.s[wX, immf:imml]` selection syntax, including the paired-range form, vector-list size/alignment, restricted indexed source registers (`z0.h..z15.h`), `w8..w11` select registers, `.s` matrix suffix, and lane range `[0,7]`. Its integration role is to freeze parser diagnostics for the “long subtract/accumulate” variant. Main risk is that the long-form `immf:imml` diagnostic text is very specific and can break on parser refactors.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmlsl.s`
Positive MC coverage for `bfmlsl` under `+sme2`, mirroring `bfmlal.s` but for the subtract-long form. It exercises non-indexed, indexed, grouped (`vgx2`/`vgx4`), and grouped-list-to-grouped-list operand forms, with alias normalization checked through `CHECK-INST`. Dependencies are the standard LLVM MC pipeline and SME2 gating. Study note: this file is useful for spotting the opcode-bit deltas between `bfmlal` and `bfmlsl`, because operand matrices are intentionally parallel.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmopa-diagnostics.s`
Negative tests for `bfmopa` with `+sme-b16b16`. The important visible rules are restricted predicates `p0..p7` without element suffix, valid ZA tile selection (`za1.h` accepted, `za2.h` rejected here), and BF16 element-width matching across the vector operands. Integration role is strict diagnostic locking for the masked outer-product accumulator form. Risk: tile-validity semantics are only observable through examples here, so future readers need companion positive tests to infer the complete legal set.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmopa.s`
Positive encoding tests for `bfmopa` under `+sme-b16b16`. Important symbols are the ZA half-precision tiles (`za0.h`/`za1.h`), dual masked predicates `pN/m`, and BF16 source vectors; `CHECK-ERROR` verifies missing-feature rejection and `CHECK-UNKNOWN` covers decode fallback with SME2 disabled. Integration-wise, this locks the outer-product encoding table and disassembly spelling. Study note: compared with the matrix-list instructions above, this is a scalar opcode family keyed more by predicate/tile fields than by complex vector-list grouping.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmops-diagnostics.s`
Negative companion for `bfmops`, structurally parallel to `bfmopa-diagnostics.s`. It validates the same restricted predicate syntax, tile legality, and BF16 element-width checks, but for the subtract form. Its role is mainly regression protection for diagnostic reuse across `bfmopa`/`bfmops`. Risk is duplicated logic: wording mismatches between sibling instructions would show up here first.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmops.s`
Positive encoding coverage for `bfmops` under `+sme-b16b16`. The file verifies the subtract outer-product opcode encodings, tile/predicate/source operand printing, and round-trip assembly/disassembly. Dependencies are the usual MC/object/disassembler chain with feature gating and unknown-decoder checks. Study note: it is the direct opcode sibling of `bfmopa.s`; comparing byte patterns shows the operation bit changes without changing operand class structure.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmul-diagnostics.s`
Negative tests for `bfmul` under `+sme2,+sve-bfscale`. The key constraints are grouped-list cardinality/alignment for 2-register and 4-register forms, matching element types, restricted single-vector register range (`z0.h..z15.h`), and correct destination/source operand class combinations for list-vs-list and list-vs-single variants. Integration role is parser validation for a non-ZA grouped-vector arithmetic instruction. Risk is combinatorial complexity: many near-duplicate invalid cases exist because the instruction supports several operand arities.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmul.s`
Positive coverage for `bfmul` requiring both `+sme2` and `+sve-bfscale`. It tests 2-register and 4-register grouped lists in list-single and list-list forms, with canonical spacing in `CHECK-INST` and raw byte locking in `CHECK-ENCODING`. The dual feature requirement is the most important configuration detail, and `CHECK-ERROR` confirms both are required. Study note: unlike many SME2 tests here, this instruction operates on grouped Z registers directly rather than ZA tiles.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfscale-diagnostics.s`
Negative tests for `bfscale` with `+sme2,+sve-bfscale`. Besides ordinary list cardinality/alignment and restricted `z0.h..z15.h` single-vector constraints, this file makes an extra invariant visible: source grouped operands must match the destination register list (`operand must match destination register list`). Integration role is to pin validator behavior for both list-single and list-list forms. Risk is semantic coupling between destination identity and source validation, which is easy to break during assembler matcher refactors.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfscale.s`
Positive encoding tests for `bfscale` with both SME2 and BFScale enabled. It covers 2-register and 4-register grouped-list forms, in both list-single and list-list variants, and verifies exact bytes, canonical disassembly, missing-feature diagnostics, and unknown decoding without SME2. Study note: this is the positive counterpart to `bfmul`; the operand shapes are similar, but `bfscale` enforces destination/source list identity in its legal forms. Risk is mostly around grouped-register pretty-print canonicalization.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfsub-diagnostics.s`
Negative tests for `bfsub` under `+sme-b16b16`. Visible constraints are `w8..w11` select registers, immediate offset range `[0,7]`, legal `vgx2`/`vgx4` vector-list shapes, and `.h` matrix suffix requirements. Integration-wise, it protects the parser for a simpler ZA-update instruction that takes only a matrix slice and one grouped vector list. Study note: because operands are simpler than `bfmls*`, the diagnostics isolate list-shape and matrix-suffix validation clearly.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfsub.s`
Positive MC coverage for `bfsub` with `+sme-b16b16`. It exercises `vgx2` and `vgx4` list forms plus alias spellings without explicit grouping, with standard encoding, error, unknown, and re-disassembly checks. Important symbols are `za.h[wX, imm, vgxN]` plus grouped BF16 vector lists. Risk is mostly around alias normalization and preserving distinct encodings for `vgx2` vs `vgx4`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfvdot-diagnostics.s`
Negative validation for `bfvdot` under `+sme2`. The file captures operand rules for `za.s` destination tiles, `w8..w11` selectors, offset range `[0,7]`, mandatory `vgx2` grouping, 2-vector aligned lists, and lane range `[0,3]` for the indexed BF16 source. Integration role is to lock the parser for this vector-dot-product form. Risk is hidden semantic asymmetry: unlike other BF16 indexed forms, lane range is `[0,3]`, so generic lane validators would be wrong here.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfvdot.s`
Positive tests for `bfvdot` under `+sme2`. It covers `za.s[wX, imm, vgx2]`, 2-vector BF16 lists, and indexed BF16 lanes, including alias printing without explicit `vgx2` in some source spellings. Dependencies are the standard MC/disassembler round-trip plus feature gating. Study note: this file is the clearest positive reference for the instruction’s reduced lane space and fixed `vgx2` grouping.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bmopa-diagnostics.s`
Negative parser tests for `bmopa` under `+sme2`. They enforce legal ZA tile range (`za0.s`..`za3.s` implied by diagnostics), correct predicate form (`pN/m`, restricted to `p0..p7`), and matching `.s` element widths on vectors. Integration role is diagnostic stability for boolean/bitwise matrix outer-product accumulation. Risk is that one `CHECK-NEXT` line drops the mnemonic prefix before `za0.s`, so this file is slightly more brittle/readability-poor than most.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bmopa.s`
Positive encoding coverage for `bmopa` under `+sme2`. It locks tile, predicate, and source-vector encodings for `za0.s`..`za3.s` with masked predicates and 32-bit vector elements. Standard run lines verify missing-feature errors, decode-as-unknown without SME2, and reassembly stability. Study note: compare with `bfmopa.s` to see the same operand class pattern applied to `.s` rather than `.h` BF16 elements.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bmops-diagnostics.s`
Negative counterpart to `bmopa-diagnostics.s` for the subtract form. It validates the same tile range, predicate restrictions, and element-width rules, so its main integration value is ensuring the sibling opcode shares validator behavior and diagnostic text. Risk is duplicated maintenance: any parser wording changes must stay synchronized across both files.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bmops.s`
Positive encoding tests for `bmops` under `+sme2`. The structure mirrors `bmopa.s`, verifying the subtract opcode encoding while keeping tile/predicate/source operand classes identical. Dependencies are the standard LLVM MC/FileCheck pipeline with feature gating and unknown decode checks. Study note: this is another paired-opcode file where byte deltas, not operand grammar, are the primary thing being locked.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/directive-arch.s`
A focused directive test for `.arch armv9-a+sme2` and `.arch armv9-a+nosme2`. It proves that the architecture directive alone enables SME2 parsing for a following `add za.s[...]` instruction and that disassembly canonicalizes to include `vgx2`. Integration role is feature-state plumbing rather than opcode coverage. Risk is minimal but important: assembler directive handling must correctly toggle extension state mid-file.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fadd-diagnostics.s`
Negative tests for ZA slice `fadd` under `+sme2,+sme-f64f64`. They encode common constraints: immediate range `[0,7]`, select register range `w8..w11`, correct list sizes/alignment for `vgx2` and `vgx4`, and separate coverage for `.d` and `.s` matrix/list types. Integration role is validator coverage for both generic SME2 single-precision and extension-gated double-precision forms. Study note: the presence of `.d` cases reveals that only double-precision needs `+sme-f64f64`, while `.s` remains under plain SME2 in the positive file.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fadd.s`
Positive coverage for ZA slice `fadd`, spanning `.d` forms gated by `+sme-f64f64` and `.s` forms gated by plain `+sme2`, each with `vgx2` and `vgx4` grouped lists. The file is effectively two opcode matrices in one, sharing the same MC/disassembly round-trip structure. Important configuration detail: `CHECK-ERROR` on `.d` cases explicitly mentions both `sme2` and `sme-f64f64`. Risk is mixed feature semantics in one file, which can obscure whether a failure belongs to the generic or extended path.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fclamp-diagnostics.s`
Negative tests for `fclamp` under `+sme2`. They focus on grouped-list shape and alignment across 2-register and 4-register forms, plus element-width consistency between grouped destination vectors and the two scalar/vector clamp operands. Integration role is parser/validator protection for a grouped-Z-register floating-point instruction rather than a ZA-tile instruction. Risk is that “matching element type” and “invalid element width” cases overlap conceptually, so diagnosis ordering matters.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fclamp.s`
Positive MC coverage for `fclamp` across `.d`, `.h`, and `.s` element widths and across 2-register and 4-register grouped destinations. It verifies canonical explicit-list printing, raw encodings, missing-SME2 rejection, and decode fallback. The main dependency is only `+sme2`; no extra subtype feature is required in this visible subset. Study note: this file broadens the SME2 test surface beyond ZA updates, showing grouped-Z arithmetic/transform instructions with mixed scalar inputs.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvt-diagnostics.s`
Negative parser tests for `fcvt` under `+sme2`. Visible rules are that the source must be a 2-vector `.s` list aligned on an even-numbered register, and the destination is a single `.h` vector; mismatched destination/source element widths are rejected. Integration role is to pin a narrow conversion grammar. Risk is low, but this file is easy to confuse with `fcvtn*`; the distinction is mostly opcode semantics, not operand shape.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvt.s`
Positive encoding tests for `fcvt zN.h, {zM.s, zM+1.s}` under `+sme2`. It covers a few register combinations, checks exact bytes, canonical brace formatting, feature rejection, and unknown decode without SME2. Integration role is narrow but important because conversion instructions often share matcher fragments. Study note: the small operand matrix suggests the main thing being tested is opcode selection, not broad operand combinatorics.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvtn-diagnostics.s`
Negative tests for `fcvtn` under `+sme2`, structurally parallel to `fcvt-diagnostics.s`. They validate the same 2-vector `.s` list shape and `.h` destination requirement, with one case specifically reporting `invalid element width` for `z0.s` destination. Integration role is to freeze the distinct narrowing-conversion parser behavior. Risk is similar to `fcvt`: nearby instruction families can easily drift in diagnostic wording.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvtn.s`
Positive coverage for `fcvtn zN.h, {zM.s, zM+1.s}` under `+sme2`. It uses the standard LLVM MC round-trip harness and a small set of representative register selections to lock encodings and disassembly spelling. The opcode bytes differ from `fcvt.s`, but operand grammar is the same. Study note: this file is best read side-by-side with `fcvt.s` to isolate the narrowing opcode bit changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvtzs-diagnostics.s`
Negative tests for grouped `fcvtzs` under `+sme2`. The visible constraints are aligned 2-register grouped `.s` lists on both source and destination, with element-type compatibility enforced. Integration role is parser validation for signed-conversion on grouped vectors rather than single-vector or ZA forms. Risk is mainly that grouped destination/source errors can mask each other, so ordering of validation is part of the contract.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvtzs.s`
Positive MC coverage for `fcvtzs` on grouped `.s` lists under `+sme2`. It exercises both 2-register and 4-register grouped-list forms, verifies canonical disassembly, and locks byte encodings plus unknown-feature fallback behavior. Important symbols are grouped brace forms like `{z0.s - z3.s}` on both destination and source. Study note: this is another grouped-Z instruction family whose operand grammar resembles `bfscale`/`bfmul`, but with conversion semantics instead of arithmetic.
