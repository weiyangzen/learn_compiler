## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1h-diagnostics.s`
Purpose: negative assembler coverage for `ldnt1h` halfword non-temporal loads. Symbols/config: single `RUN` uses `llvm-mc` with `-mattr=+sve2p1`; checks reject bad vector-list arity/alignment, bad `pn` range or predication form, and out-of-range `mul vl` immediates. Deps/integration: `FileCheck` validates parser/diagnostic text for the AArch64 SVE2.1 MC frontend. Risks/study: these tests pin exact wording, so harmless diagnostic text changes can fail the suite.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1h.s`
Purpose: positive encoding/disassembly test for `ldnt1h` with 2-vector and 4-vector forms. Symbols/config: `CHECK-INST`, `CHECK-ENCODING`, `CHECK-ERROR`, `CHECK-UNKNOWN`; features accepted under `+sme2` or `+sve2p1`, rejected otherwise; covers register-offset, base-only, and `mul vl` addressing with `lsl #1`. Deps/integration: drives `llvm-mc`, `llvm-objdump`, `sed`, `FileCheck` to verify encode, decode, and round-trip stability. Risks/study: encodings differ by list width and addressing mode bits, so decoder aliasing/regression is the main concern.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1w-diagnostics.s`
Purpose: negative coverage for `ldnt1w` word non-temporal loads. Symbols/config: same structure as `ldnt1h-diagnostics`, but validates `.s` element types and `lsl #3` syntactic rejection patterns plus `mul vl` immediate range checks. Deps/integration: exercises MC operand validation for SVE2.1 load-list rules. Risks/study: confirms that vector-list alignment rules are independent of element width naming.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1w.s`
Purpose: positive MC test for `ldnt1w`. Symbols/config: feature gate is `+sme2` or `+sve2p1`; covers 2-lane and 4-lane lists, register-offset with `lsl #2`, base-only, and signed `mul vl` offsets. Deps/integration: assembler, disassembler, unknown-decoder, and re-encode pipeline are all checked. Risks/study: good reference for how word width changes the shift scale and encoding bytes relative to `ldnt1h`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/orqv-diagnostics.s`
Purpose: negative test for `orqv` horizontal OR-reduction instructions. Symbols/config: checks restricted predicate range `p0..p7`, invalid destination register class rejection, and element-width mismatch errors. Deps/integration: validates parser/type-checking for new SVE2.1 reduction forms. Risks/study: useful to distinguish “wrong register class” diagnostics from “wrong element width” diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/orqv.s`
Purpose: positive encoding coverage for `orqv` across `.b/.h/.s/.d`. Symbols/config: enabled by `+sme2p1` or `+sve2p1`; destination is Neon `vN`, predicate restricted to `p0..p7`, source is `zN.<elt>`. Deps/integration: checks encoding tables, feature gating, and unknown disassembly when both feature bits are disabled. Risks/study: this file is a compact map of how element width flips the middle opcode byte.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pext-diagnostics.s`
Purpose: negative test for predicate extract `pext`. Symbols/config: validates 1- or 2-predicate operand forms, suffix consistency, `pn8..pn15` restriction, and per-width lane ranges (`[0,1]` or `[0,3]`). Deps/integration: targets MC parsing for predicate tuple syntax and lane immediates. Risks/study: lane ranges depend on operand form, so this guards easy off-by-one mistakes in matcher tables.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pext.s`
Purpose: positive coverage for `pext` scalar predicate and predicate-pair forms over `.b/.h/.s/.d`. Symbols/config: feature gate `+sme2` or `+sve2p1`; encodes both `pN.<t>, pnM[idx]` and `{pN.<t>, pN+1.<t>}, pnM[idx]`. Deps/integration: verifies assembler/disassembler agreement and unknown decode when features are absent. Risks/study: wraparound pair syntax like `{p15.h, p0.h}` is accepted here and is worth noting when studying tuple encoding.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmlal-diagnostics.s`
Purpose: negative validation for `pmlal`, one of the polynomial multiply-long forms gated by AES-related SVE features. Symbols/config: `RUN` uses `-mattr=+sve2p1,+sve-aes2`; checks tuple size/alignment, tuple element suffix `.q`, and source element width `.d`. Deps/integration: exercises matcher logic for combined feature requirements and tuple operands. Risks/study: demonstrates that this instruction is sensitive both to tuple cardinality and source width, not just mnemonic presence.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmlal.s`
Purpose: positive encoding test for `pmlal`. Symbols/config: accepted under `+sve-aes2,+sve2p1` or `+sve-aes2,+ssve-aes`; tests 2-register `.q` destination tuples with `.d` sources. Deps/integration: checks opcode bytes, feature gating text, object/disassembly round-trip. Risks/study: notable because gating text references both SVE and `ssve-aes`, so feature interactions matter.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmov-diagnostics.s`
Purpose: negative coverage for both directions of `pmov` between predicates and vector lanes. Symbols/config: validates lane restrictions by width, default-lane assumptions, and rejection of mismatched predicate widths on reverse moves. Deps/integration: targets operand parser branches for `p <- z[idx]` and `z[idx] <- p`. Risks/study: reverse-form diagnostics vary between bad lane and bad predicate type, so this file captures subtle matcher precedence.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmov.s`
Purpose: positive encoding/disassembly coverage for `pmov` in both directions and all widths. Symbols/config: feature gate `+sme2p1` or `+sve2p1`; tests explicit and omitted `[0]` aliases, bare `zN`/`pN.b` shorthands, and multiple lane values for `.h/.s/.d`. Deps/integration: good end-to-end MC regression for aliases plus canonical disassembly normalization. Risks/study: canonical output often inserts `[0]` or drops it depending on width, so this is an aliasing reference file.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmull-diagnostics.s`
Purpose: negative validation for `pmull`. Symbols/config: mirrors `pmlal-diagnostics` but for multiply without accumulation; requires `+sve2p1,+sve-aes2`, `.q` destination tuple, `.d` sources, and aligned 2-register tuple. Deps/integration: parser/type-checking regression coverage. Risks/study: useful paired study with `pmlal` because only opcode semantics differ; operand constraints are the same.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmull.s`
Purpose: positive encoding coverage for `pmull`. Symbols/config: same feature combinations as `pmlal.s`; three representative tuples verify low/high register values and opcode bytes. Deps/integration: asserts encoding, decode, feature-gated rejection, and unknown fallback. Risks/study: compare against `pmlal.s` to isolate opcode-bit differences.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ptrue-diagnostics.s`
Purpose: negative coverage for SVE2.1 `ptrue` on predicate-as-counter registers. Symbols/config: rejects `pn7` and missing element suffix, explicitly requiring `pn8..pn15` plus width. Deps/integration: validates specialized `PN` register class handling in the assembler. Risks/study: short file, but important because plain SVE `ptrue pN.<t>` has different operand rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ptrue.s`
Purpose: positive encoding coverage for `ptrue pnN.<t>`. Symbols/config: enabled by `+sme2` or `+sve2p1`; covers `.b/.h/.s/.d` and several `pn8..pn15` values. Deps/integration: tests encoding tables and disassembler rendering for predicate-as-counter registers. Risks/study: a good opcode reference for `PN` register numbering across widths.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sdot-diagnostics.s`
Purpose: negative validation for SVE2.1 `sdot` lane and full-vector forms on halfword sources accumulating to signed word destinations. Symbols/config: checks lane range `[0,3]`, illegal destination/source widths, and repeats failures after `movprfx` to guard prefix-path validation. Deps/integration: exercises matcher paths that interact with `movprfx`-compatible instructions. Risks/study: the duplicated `movprfx` cases help catch bugs where prefixed forms skip normal operand validation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sdot.s`
Purpose: positive encoding coverage for `sdot` with lane and full-vector forms. Symbols/config: feature gate `+sme2` or `+sve2p1`; includes `movprfx`-preceded cases and plain forms, all on `z?.s, z?.h, z?.h[imm]` or `z?.h`. Deps/integration: validates assembler, decoder, and prefixed instruction compatibility. Risks/study: useful as a lane-form encoding reference distinct from the unindexed form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/smaxqv-diagnostics.s`
Purpose: negative test for signed max reduction `smaxqv`. Symbols/config: predicate restricted to `p0..p7`, destination must be `vN`, and source/destination element widths must match. Deps/integration: parser and type-check coverage for new reduction opcodes. Risks/study: closely parallels `orqv`/`sminqv`/`umaxqv`/`uminqv`, so changes should stay synchronized.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/smaxqv.s`
Purpose: positive encoding coverage for `smaxqv` on all element widths. Symbols/config: enabled by `+sme2p1` or `+sve2p1`; destination is `vN.16b/8h/4s/2d`, source is matching `zN`. Deps/integration: checks opcode selection across widths and feature gating. Risks/study: compare with `sminqv.s`/`umaxqv.s`/`uminqv.s` to see the small opcode-byte deltas.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sminqv-diagnostics.s`
Purpose: negative validation for signed min reduction `sminqv`. Symbols/config: identical structural checks to `smaxqv-diagnostics` but for the min opcode. Deps/integration: keeps diagnostic behavior aligned across signed reduction mnemonics. Risks/study: important for consistency; likely to break if shared matcher predicates drift.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sminqv.s`
Purpose: positive encoding coverage for `sminqv`. Symbols/config: same operand matrix as `smaxqv.s`, with feature gate `+sme2p1` or `+sve2p1`. Deps/integration: encode/decode regression for the signed-min reduction table. Risks/study: opcode bytes differ slightly from `smaxqv`; good comparative study file.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqcvtn-diagnostics.s`
Purpose: negative coverage for signed saturating narrow convert `sqcvtn`. Symbols/config: checks source tuple must be exactly two consecutive `.s` vectors aligned on even register numbers, and destination must be `.h`. Deps/integration: tests tuple parsing and width rules for narrowing conversions. Risks/study: highlights that the source is a tuple operand, not a single vector.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqcvtn.s`
Purpose: positive encoding test for `sqcvtn z?.h, {z?.s-z?.s}`. Symbols/config: enabled by `+sme2` or `+sve2p1`; covers low, middle, and top register tuples. Deps/integration: validates opcode bytes, decode, and unknown fallback. Risks/study: compact example of tuple-register encoding in narrow-convert instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqcvtun-diagnostics.s`
Purpose: negative coverage for signed-to-unsigned saturating narrow convert `sqcvtun`. Symbols/config: same tuple/width validations as `sqcvtn`, but unsigned destination semantics. Deps/integration: keeps parser/type checks aligned between the signed and mixed signedness variants. Risks/study: useful for confirming only the opcode, not the operand model, changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqcvtun.s`
Purpose: positive encoding coverage for `sqcvtun`. Symbols/config: feature gate `+sme2` or `+sve2p1`; representative tuple encodings across register space. Deps/integration: end-to-end MC regression for this narrow-convert opcode. Risks/study: compare middle encoding byte against `sqcvtn.s` to see signedness-specific opcode selection.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqrshrn-diagnostics.s`
Purpose: negative validation for signed rounding shift-right narrow `sqrshrn`. Symbols/config: checks tuple size/alignment, destination/source width relation, and immediate range `[1,16]` for `.s -> .h`. Deps/integration: exercises immediate-range checking layered on top of tuple parsing. Risks/study: immediate diagnostics are explicit and likely reused by sibling narrowing instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqrshrn.s`
Purpose: positive encoding coverage for `sqrshrn` from `.s` tuple to `.h`. Symbols/config: feature gate `+sme2` or `+sve2p1`; tests several shift immediates including extremes `#16` and `#1`. Deps/integration: assembler/disassembler and no-hex objdump output checks. Risks/study: helpful for studying how immediates are packed into the opcode.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqrshrun-diagnostics.s`
Purpose: negative validation for signed-to-unsigned rounding shift-right narrow `sqrshrun`. Symbols/config: same tuple/width/immediate checks as `sqrshrn-diagnostics`. Deps/integration: confirms shared narrowing-immediate logic across signedness variants. Risks/study: useful paired file when changing immediate validation code.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqrshrun.s`
Purpose: positive encoding coverage for `sqrshrun`. Symbols/config: feature gate `+sme2` or `+sve2p1`; representative source tuples and immediates. Deps/integration: round-trip encode/decode regression. Risks/study: compare against `sqrshrn.s` for opcode-bit differences tied to unsigned destination semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1b-diagnostics.s`
Purpose: negative coverage for multi-vector byte stores `st1b`. Symbols/config: rejects malformed 2-/4-vector lists, invalid predicate-as-counter range `pn8..pn15`, and bad `mul vl` immediate multiples/ranges. Deps/integration: MC parser regression for list-store addressing forms. Risks/study: same structural rules recur across `st1h/w/d` and non-temporal variants.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1b.s`
Purpose: positive encoding coverage for `st1b` 2-vector and 4-vector forms. Symbols/config: enabled by `+sme2` or `+sve2p1`; tests register-offset, base-only, and `mul vl` addressing without scaling suffix for bytes. Deps/integration: encode/decode/unknown round-trip for structured stores. Risks/study: reference file for how list width toggles encoding bits in byte stores.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1d-diagnostics.s`
Purpose: negative coverage for `st1d` multi-vector doubleword stores. Symbols/config: same validations as `st1b-diagnostics`, but register-offset requires `lsl #3` and the list elements are `.d`. Deps/integration: parser/type checks for widest structured store form. Risks/study: good to compare immediate and scale rules against `st1h`/`st1w`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1d.s`
Purpose: positive encoding coverage for `st1d`. Symbols/config: feature gate `+sme2` or `+sve2p1`; covers 2-register and 4-register lists, `lsl #3`, base-only, and `mul vl` offsets. Deps/integration: validates MC encode/decode and unknown decode when features are off. Risks/study: useful for studying tuple-list encoding at the widest scalar element size.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1d_q-diagnostics.s`
Purpose: negative coverage for SVE2.1-only scalar-list `st1d {zN.q}` form. Symbols/config: rejects non-restricted predicates, predication modifiers/suffixes, and immediate range outside `[-8,7]`; the visible leading `-26` line is anomalous file content and likely intentional corruption/noise. Deps/integration: tests pure `+sve2p1` parser behavior rather than SME2 sharing. Risks/study: the stray first line is a maintenance hazard if tools ever start parsing it differently.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1d_q.s`
Purpose: positive encoding coverage for single-`q` `st1d`. Symbols/config: only `+sve2p1` is required; accepts braced and unbraced `zN.q` spelling, register-offset `lsl #3`, base-only, and `mul vl` immediates. Deps/integration: encode/decode and canonical disassembly tests for the alias form. Risks/study: alias normalization to `{ zN.q }` is a key behavior pinned here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1h-diagnostics.s`
Purpose: negative coverage for `st1h` multi-vector halfword stores. Symbols/config: validates vector-list structure, `pn8..pn15` usage, and `mul vl` index constraints; register-offset examples use `lsl #3` in invalid cases to provoke operand rejection. Deps/integration: MC matcher regression for halfword structured stores. Risks/study: complements `st1h.s`, where valid forms use `lsl #1`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1h.s`
Purpose: positive encoding coverage for `st1h`. Symbols/config: feature gate `+sme2` or `+sve2p1`; valid register-offset form uses `lsl #1`, plus base-only and `mul vl` cases for 2- and 4-vector lists. Deps/integration: assembler/disassembler round-trip for halfword structured stores. Risks/study: easy source for checking how element size affects shift amount.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1q-diagnostics.s`
Purpose: negative coverage for vector-plus-scalar-address `st1q`. Symbols/config: rejects bad `p0..p7` predicate usage, wrong order of base/index operands, use of `sp` as scalar offset register, and wrong source element suffix in `[zN.d, xM]`. Deps/integration: exercises less common addressing parser paths unique to `q` stores. Risks/study: this file is important because its addressing form is structurally unlike the `xbase, xoffset` structured stores.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1q.s`
Purpose: positive encoding coverage for `st1q`. Symbols/config: SVE2.1-only; uses predicate `p0..p7`, vector base `[zN.d, xM]` or `[zN.d]`, and single `{zN.q}` tuples. Deps/integration: encode/decode and unknown-disassembly regression for the vector-indexed store family. Risks/study: concise reference for the unusual vector-base addressing syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1w-diagnostics.s`
Purpose: negative coverage for `st1w` multi-vector word stores. Symbols/config: same vector-list and `pn8..pn15` checks as sibling files, with out-of-range `mul vl` indices and invalid `lsl #3` examples. Deps/integration: parser/type-check regression. Risks/study: matches `st1w.s`, where valid register-offset scale is `lsl #2`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1w.s`
Purpose: positive encoding coverage for `st1w`. Symbols/config: feature gate `+sme2` or `+sve2p1`; tests 2-/4-vector lists, `lsl #2`, base-only, and signed `mul vl` offsets. Deps/integration: standard encode/decode/unknown suite coverage. Risks/study: compare with `st1h.s`/`st1d.s` to map element-size-dependent shift bits.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1w_q-diagnostics.s`
Purpose: negative coverage for single-`q` `st1w`. Symbols/config: rejects invalid `p0..p7` use and out-of-range immediate offsets outside `[-8,7]`; predication modifiers/suffixes are not allowed. Deps/integration: pure SVE2.1 parser validation for `q`-element word stores. Risks/study: keeps single-`q` forms distinct from the multi-vector list store family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1w_q.s`
Purpose: positive encoding coverage for SVE2.1-only `st1w {zN.q}`. Symbols/config: supports braced and unbraced aliases, `lsl #2`, base-only, and `mul vl` immediates with `p0..p7`. Deps/integration: encode/decode/canonicalization regression. Risks/study: another alias-normalization file where disassembly always prints braces.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st2q-diagnostics.s`
Purpose: negative coverage for `st2q` structured `q` stores. Symbols/config: rejects bad `p0..p7` usage, invalid `/m` modifier, wrong suffix on predicates, and immediates not multiples of 2 or outside `[-16,14]`. Deps/integration: matcher regression for tuple-size-specific immediate rules. Risks/study: immediate constraints scale with tuple count; this file makes that explicit.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st2q.s`
Purpose: positive encoding coverage for `st2q`. Symbols/config: enabled by `+sme2p1` or `+sve2p1`; tests two-`q` tuples with register-offset `lsl #4`, base-only, and `mul vl` immediates. Deps/integration: encode/decode and unknown fallback coverage for structured quadword stores. Risks/study: good example of tuple wraparound `{z31.q, z0.q}` being accepted.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st3q-diagnostics.s`
Purpose: negative coverage for `st3q`. Symbols/config: uses `+sme2p1` in `RUN`; validates `p0..p7` restriction, rejects `/m`, and enforces immediate multiples of 3 within `[-24,21]`. Deps/integration: matcher regression for three-register structured `q` tuples. Risks/study: tuple-size-dependent immediates are easy to break in shared codegen tables.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st3q.s`
Purpose: positive encoding coverage for `st3q`. Symbols/config: feature gate `+sme2p1` or `+sve2p1`; covers three-`q` tuples, `lsl #4`, base-only, and `mul vl` offsets including wraparound tuple `{z31.q, z0.q, z1.q}`. Deps/integration: end-to-end MC regression for 3-way structured stores. Risks/study: wraparound tuple spelling is canonicalized as a range when possible, but not when wrapping.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st4q-diagnostics.s`
Purpose: negative coverage for `st4q`. Symbols/config: same predicate restrictions as `st2q/st3q`, with immediate multiples of 4 in `[-32,28]`. Deps/integration: validates four-register tuple matching and offset rules. Risks/study: four-way tuple rules mirror the older multi-vector store family, so shared validation bugs are possible.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st4q.s`
Purpose: positive encoding coverage for `st4q`. Symbols/config: `+sme2p1` or `+sve2p1`; tests 4-`q` tuples, `lsl #4`, base-only, and `mul vl` offsets, including wraparound `{z31.q, z0.q, z1.q, z2.q}`. Deps/integration: regression for the widest structured `q` store. Risks/study: useful counterpart to `st4q-diagnostics.s` when debugging tuple-list parsing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1b-diagnostics.s`
Purpose: negative coverage for non-temporal byte stores `stnt1b`. Symbols/config: same vector-list, `pn8..pn15`, and `mul vl` index checks as `st1b-diagnostics`. Deps/integration: parser/diagnostic regression for the NT-store opcode family. Risks/study: ensures NT mnemonics inherit the same operand validator behavior as temporal stores.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1b.s`
Purpose: positive encoding coverage for `stnt1b`. Symbols/config: feature gate `+sme2` or `+sve2p1`; covers 2-/4-vector lists, register-offset, base-only, and `mul vl` forms. Deps/integration: encode/decode/unknown checks for NT byte stores. Risks/study: compare against `st1b.s` to isolate opcode-bit changes due to non-temporal semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1d-diagnostics.s`
Purpose: negative coverage for non-temporal doubleword stores `stnt1d`. Symbols/config: validates vector-list alignment, `pn8..pn15`, `lsl #3`-style addressing expectations, and immediate multiple/range checks. Deps/integration: MC operand validator regression for widest NT store form. Risks/study: tightly parallels `st1d-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1d.s`
Purpose: positive encoding coverage for `stnt1d`. Symbols/config: enabled by `+sme2` or `+sve2p1`; tests 2-/4-vector lists with register-offset `lsl #3`, base-only, and `mul vl` addressing. Deps/integration: encode/decode and feature gating coverage. Risks/study: useful for seeing how NT and temporal `st1d` differ only in opcode bits, not operand grammar.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1h-diagnostics.s`
Purpose: negative coverage for non-temporal halfword stores `stnt1h`. Symbols/config: same structure as `st1h-diagnostics`, validating list rules, `pn` range, and `mul vl` index constraints. Deps/integration: parser regression shared with the NT store family. Risks/study: a synchronized sibling test; divergence from `st1h-diagnostics.s` would be suspicious.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1h.s`
Purpose: positive encoding coverage for `stnt1h`. Symbols/config: feature gate `+sme2` or `+sve2p1`; valid register-offset uses `lsl #1`, plus base-only and `mul vl` addressing for 2-/4-vector lists. Deps/integration: assembler/disassembler regression for NT halfword stores. Risks/study: compare against `st1h.s` to understand NT opcode selection.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1w-diagnostics.s`
Purpose: negative coverage for non-temporal word stores `stnt1w`. Symbols/config: validates malformed vector lists, bad `pn8..pn15` usage, and immediate multiple/range constraints. Deps/integration: structured NT store operand validation for `.s` elements. Risks/study: same rule set as `st1w-diagnostics.s`, so shared helper changes should update both.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1w.s`
Purpose: positive encoding coverage for `stnt1w`. Symbols/config: enabled by `+sme2` or `+sve2p1`; covers `lsl #2`, base-only, and `mul vl` forms for 2- and 4-vector lists. Deps/integration: round-trip encode/decode and unknown fallback checks. Risks/study: good NT-store reference for word-width scaling.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/tblq-diagnostics.s`
Purpose: negative validation for `tblq`. Symbols/config: rejects mismatched element suffixes between destination, source-table tuple, and index vector. Deps/integration: parser/type checker for quad table-lookup instructions. Risks/study: small file, but it separates generic invalid-operand cases from explicit width-mismatch handling.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/tblq.s`
Purpose: positive encoding coverage for `tblq` across `.b/.h/.s/.d`. Symbols/config: feature gate `+sme2p1` or `+sve2p1`; source table is a single braced vector `{zN.<t>}` and index vector matches width. Deps/integration: encoding, decode, unknown fallback, and round-trip tests. Risks/study: useful to contrast with `tbxq.s`, which uses an unbraced middle operand.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/tbxq-diagnostics.s`
Purpose: negative validation for `tbxq`. Symbols/config: checks suffix mismatches; first error is intentionally loose (`error: invalid`), second is explicit `invalid element width`. Deps/integration: parser/type-check coverage for the table-extension variant. Risks/study: the vague first diagnostic means this test is more brittle to matcher-order changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/tbxq.s`
Purpose: positive encoding coverage for `tbxq` across all widths. Symbols/config: enabled by `+sme2p1` or `+sve2p1`; operands are `zdst.<t>, ztable.<t>, zindex.<t>`. Deps/integration: full MC encode/decode regression with unknown fallback checks. Risks/study: compare against `tblq.s` to see the difference between braced-table and plain-vector operand models.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/udot-diagnostics.s`
Purpose: negative validation for unsigned halfword `udot` lane and full-vector forms. Symbols/config: checks lane range `[0,3]`, invalid destination/source width combinations, and repeats failures after `movprfx`. Deps/integration: matcher regression for indexed and non-indexed dot-product forms. Risks/study: paired with `sdot-diagnostics.s`; keeping both in sync matters.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/udot.s`
Purpose: positive encoding coverage for `udot`. Symbols/config: feature gate `+sme2` or `+sve2p1`; includes `movprfx`-preceded and plain forms, with indexed `z?.h[imm]` and full-vector operands. Deps/integration: encode/decode regression for unsigned dot products. Risks/study: byte differences versus `sdot.s` isolate signed/unsigned opcode bits.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/umaxqv-diagnostics.s`
Purpose: negative coverage for unsigned max reduction `umaxqv`. Symbols/config: same predicate, destination-class, and element-width rules as other `*qv` reduction diagnostics. Deps/integration: parser/type checks for unsigned reduction opcode family. Risks/study: should stay mechanically parallel with `uminqv` and signed variants.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/umaxqv.s`
Purpose: positive encoding coverage for `umaxqv` over `.b/.h/.s/.d`. Symbols/config: feature gate `+sme2p1` or `+sve2p1`; destination is `vN`, predicate `p0..p7`, source `zN`. Deps/integration: encoding and round-trip coverage for unsigned max reduction. Risks/study: compare middle opcode byte with `smaxqv.s` for signedness changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uminqv-diagnostics.s`
Purpose: negative coverage for unsigned min reduction `uminqv`. Symbols/config: same structural checks as `umaxqv-diagnostics` and other `*qv` files. Deps/integration: keeps diagnostic behavior uniform across reduction mnemonics. Risks/study: consistency regression file more than semantic complexity.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uminqv.s`
Purpose: positive encoding coverage for `uminqv`. Symbols/config: enabled by `+sme2p1` or `+sve2p1`; covers all widths and representative register numbers. Deps/integration: encode/decode/unknown regression. Risks/study: compare with `umaxqv.s` to isolate min/max opcode-bit differences.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uqcvtn-diagnostics.s`
Purpose: negative validation for unsigned saturating narrow convert `uqcvtn`. Symbols/config: source must be a 2-vector `.s` tuple aligned to an even register, destination must be `.h`. Deps/integration: tuple parsing and width-rule regression for unsigned narrowing converts. Risks/study: mirrors `sqcvtn-diagnostics.s`, so behavior should remain aligned aside from mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uqcvtn.s`
Purpose: positive encoding coverage for `uqcvtn`. Symbols/config: feature gate `+sme2` or `+sve2p1`; representative tuples across register space. Deps/integration: end-to-end MC regression. Risks/study: compare against `sqcvtn.s` for unsigned-vs-signed opcode selection.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uqrshrn-diagnostics.s`
Purpose: negative validation for unsigned rounding shift-right narrow `uqrshrn`. Symbols/config: same tuple/width checks as sibling narrowing files plus immediate range `[1,16]`. Deps/integration: tests immediate validation on unsigned narrow-shift opcode. Risks/study: should remain synchronized with `sqrshrn-diagnostics.s` and `sqrshrun-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uqrshrn.s`
Purpose: positive encoding coverage for `uqrshrn`. Symbols/config: feature gate `+sme2` or `+sve2p1`; representative shift immediates and tuple placements. Deps/integration: encode/decode/no-hex output regression. Risks/study: useful immediate-encoding reference for unsigned narrowing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uzpq1-diagnostics.s`
Purpose: negative coverage for `uzpq1`, the first-half unzip/pack quad operation. Symbols/config: rejects mismatched element widths between the three vector operands. Deps/integration: simple type-check regression for this new data-movement opcode. Risks/study: minimal file; most value is ensuring width inference stays strict.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uzpq1.s`
Purpose: positive encoding coverage for `uzpq1` across `.b/.h/.s/.d`. Symbols/config: enabled by `+sme2p1` or `+sve2p1`; tests same-width three-vector forms over several register numbers. Deps/integration: encode/decode and unknown fallback coverage. Risks/study: pair with `uzpq2.s` to understand first-vs-second-half opcode differences.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uzpq2-diagnostics.s`
Purpose: negative coverage for `uzpq2`. Symbols/config: same width-mismatch checks as `uzpq1-diagnostics.s`. Deps/integration: parser/type-check regression for the second-half unzip variant. Risks/study: should stay mechanically identical to `uzpq1-diagnostics.s` except mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uzpq2.s`
Purpose: positive encoding coverage for `uzpq2` across `.b/.h/.s/.d`. Symbols/config: feature gate `+sme2p1` or `+sve2p1`; same-width three-vector forms only. Deps/integration: encode/decode regression for the second-half variant. Risks/study: compare with `uzpq1.s` to isolate the opcode nibble controlling lane-half selection.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilege-diagnostics.s`
Purpose: negative validation for `whilege` predicate-as-counter and predicate-pair forms. Symbols/config: rejects invalid `vlx1` pattern, missing pattern operand, missing `pn` suffix/range, and malformed predicate pairs. Deps/integration: parser regression for SVE2.1 `while*` family with both `pnN.<t>` and `{pN.<t>,pN+1.<t>}` results. Risks/study: demonstrates two distinct result forms sharing a mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilege.s`
Purpose: positive encoding coverage for `whilege` across `.b/.h/.s/.d`. Symbols/config: enabled by `+sme2` or `+sve2p1`; covers `pnN.<t>, xA, xB, vlx{2,4}` and predicate-pair result forms without explicit pattern operand. Deps/integration: encode/decode regression for compare-generated predicate counters. Risks/study: excellent reference for how single-`pn` and predicate-pair encodings differ.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilegt-diagnostics.s`
Purpose: negative validation for `whilegt`. Symbols/config: same invalid pattern, missing operand, bad `pn` suffix/range, and malformed predicate-pair checks as `whilege-diagnostics.s`. Deps/integration: keeps diagnostics aligned across relational variants. Risks/study: changes in shared `while*` parsing will usually need synchronized updates here too.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilegt.s`
Purpose: positive encoding coverage for `whilegt`. Symbols/config: feature gate `+sme2` or `+sve2p1`; tests single-`pn` and predicate-pair outputs over all widths with `vlx2`/`vlx4`. Deps/integration: encode/decode regression for “greater than” relation generation. Risks/study: compare with `whilege.s` to pinpoint relation-select opcode bits.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilehi-diagnostics.s`
Purpose: negative validation for unsigned `whilehi`. Symbols/config: same malformed pattern and `pn`/pair checks as other `while*` diagnostics. Deps/integration: parser/type-check coverage for unsigned relational predicate generation. Risks/study: unsigned and signed variants should only differ in opcode choice, not operand grammar.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilehi.s`
Purpose: positive encoding coverage for `whilehi`. Symbols/config: enabled by `+sme2` or `+sve2p1`; covers all widths, `vlx2`/`vlx4`, and both single-`pn` and predicate-pair outputs. Deps/integration: round-trip MC regression for unsigned “higher” relation generation. Risks/study: compare with `whilehs.s` and signed forms for opcode mapping.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilehs-diagnostics.s`
Purpose: negative validation for unsigned `whilehs`. Symbols/config: same invalid-pattern, missing-operand, bad-`pn`, and malformed-pair checks as sibling files. Deps/integration: shared parser regression for the `while*` family. Risks/study: good guard against accidental drift between signed and unsigned mnemonic handling.
