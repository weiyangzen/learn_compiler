## `sources/llvm-project/llvm/test/MC/AArch64/SME/fmops.s`
- Purpose: positive MC test for SME `fmops`, covering widening `z*.h -> za*.s` and non-widening `z*.s -> za*.s` forms.
- Important symbols/config: `RUN` lines check assembly encoding, SME feature gating (`-mattr=+sme`), objdump round-trip, and unknown-disassembly when SME is disabled.
- Dependencies/integration: relies on `llvm-mc`, `llvm-objdump`, `FileCheck`, and the AArch64 SME instruction matcher/disassembler.
- Risks/study notes: coverage is value-matrix style, so it validates many bitfield combinations but not operand rejection; useful pattern: widening uses opcode byte `0x81`, single-precision non-widening uses `0x80`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1b-diagnostics.s`
- Purpose: negative parser/semantic tests for SME `ld1b`.
- Important symbols/config: checks tile shape (`za0h.b`/`za0v.b` only), `w12-w15` row selector, lane range `0-15`, `p0-p7` with `/z`, and base/index memory operand forms.
- Dependencies/integration: exercises assembler diagnostics through `not llvm-mc ... | FileCheck`.
- Risks/study notes: diagnostics are string-exact and therefore brittle to wording changes; this file is the contract for byte-load operand validation.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1b.s`
- Purpose: positive encode/decode coverage for SME `ld1b` horizontal and vertical tile loads.
- Important symbols/config: tests both braced and unbraced tile syntax, `[xN, xM]` and `[sp]`, and all-caps parsing normalization.
- Dependencies/integration: same MC/object/disassembly round-trip pattern as other SME instruction tests.
- Risks/study notes: byte form uniquely takes unshifted index registers; horizontal vs vertical is reflected by the second encoding byte toggling between `0x00/0x80` patterns.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1d-diagnostics.s`
- Purpose: negative tests for `ld1d` operand validation.
- Important symbols/config: accepted tiles are `za[0-7]{h,v}.d`; selector lanes are only `0-1`; memory index must be `x` register with required `lsl #3`.
- Dependencies/integration: assembler diagnostic coverage only.
- Risks/study notes: this file makes the element-size-scaled addressing rule explicit; the required shift is part of the semantic contract.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1d.s`
- Purpose: positive tests for doubleword tile loads.
- Important symbols/config: horizontal and vertical `ld1d`, brace/no-brace syntax aliases, `[xN, xM, lsl #3]` and `[sp]` forms.
- Dependencies/integration: validates encoding, feature gating, unknown disassembly without SME, and round-trip disassembly.
- Risks/study notes: tile namespace grows to `za0-za7` for `.d`; lane index shrinks to `0-1`, matching the diagnostics file.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1h-diagnostics.s`
- Purpose: negative tests for `ld1h`.
- Important symbols/config: accepted tiles are `za[0-1]{h,v}.h`, lane range `0-7`, required index shift `lsl #1`, predicate must be `p0-p7/z`.
- Dependencies/integration: MC diagnostic checks.
- Risks/study notes: this file shows the consistent scaling rule across `ld1*`: lane count decreases and required memory shift increases with element width.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1h.s`
- Purpose: positive assembler/disassembler coverage for halfword tile loads.
- Important symbols/config: horizontal and vertical forms, brace/no-brace aliases, `[xN, xM, lsl #1]`, `[sp]`.
- Dependencies/integration: common LLVM MC/FileCheck pipeline.
- Risks/study notes: only `za0-za1` are valid for `.h`; encoding differences between horizontal and vertical again appear as a single orientation bit.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1q-diagnostics.s`
- Purpose: negative tests for quadword tile loads.
- Important symbols/config: tiles are `za[0-15]{h,v}.q`, selector immediate must be exactly `0`, and indexed memory must use `lsl #4`.
- Dependencies/integration: parser/diagnostic coverage via `llvm-mc`.
- Risks/study notes: the `.q` form is a special-case lane-selection model: row register remains constrained but sub-lane offset disappears.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1q.s`
- Purpose: positive tests for `ld1q`.
- Important symbols/config: covers horizontal/vertical variants, brace/no-brace syntax, `[xN, xM, lsl #4]`, `[sp]`.
- Dependencies/integration: encoding/disassembly round-trip plus SME gating.
- Risks/study notes: `.q` expands tile namespace to `za0-za15`; all tested offsets are zero because that is the only legal value.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1w-diagnostics.s`
- Purpose: negative tests for `ld1w`.
- Important symbols/config: tiles are `za[0-3]{h,v}.s`, lane range `0-3`, indexed memory requires `lsl #2`, predicate requires `/z`.
- Dependencies/integration: assembler error text checks.
- Risks/study notes: complements the positive file by defining the exact acceptance envelope for singleword tile loads.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1w.s`
- Purpose: positive tests for `ld1w` horizontal and vertical forms.
- Important symbols/config: brace/no-brace aliases, scaled index form `[xN, xM, lsl #2]`, `[sp]`.
- Dependencies/integration: standard LLVM MC + objdump + FileCheck workflow.
- Risks/study notes: valid `.s` tiles are `za0-za3`; this file is a good reference for how addressing scale tracks element width.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ldr-diagnostics.s`
- Purpose: negative tests for SME `ldr za[...]`.
- Important symbols/config: operand must be plain `za`, selector register is `w12-w15`, selector immediate `0-15`, memory is either `[xN]` or `[xN, #imm, mul vl]` with matched offset/immediate.
- Dependencies/integration: assembler diagnostics only.
- Risks/study notes: includes an “unpredictable instruction” case when tile selector and `mul vl` displacement disagree, which is stronger than ordinary syntax rejection.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ldr.s`
- Purpose: positive tests for loading ZA array slices with `ldr`.
- Important symbols/config: checks bare base form and `#imm, mul vl` addressing; `llvm-objdump` uses `--no-print-imm-hex` to stabilize textual checks.
- Dependencies/integration: assembler/disassembler feature-gated SME testing.
- Risks/study notes: unlike `ld1*`, this targets full `za[w, imm]` slice addressing rather than typed `za?h.?`/`za?v.?` tile fragments.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/mova-diagnostics.s`
- Purpose: exhaustive negative tests for `mova`/`mov` tile-vector transfers.
- Important symbols/config: validates restricted predicates, legal tile families per element width, row register range, lane limits (`.b/.h/.s/.d/.q`), and vector element-width matching.
- Dependencies/integration: drives the assembler’s alias handling because both `mova` and `mov` spellings are checked.
- Risks/study notes: this is a key semantic contract file; it documents the width-to-tile-range mapping and the ambiguous-failure behavior for vector-to-tile forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/mova.s`
- Purpose: large positive coverage set for `mova` and its `mov` aliases in both tile-to-vector and vector-to-tile directions.
- Important symbols/config: covers all element widths `.b/.h/.s/.d/.q`, both horizontal and vertical tiles, many tile-number ranges (`za0` up to `za15` depending on width), and alias canonicalization to `mov` in disassembly.
- Dependencies/integration: heavy integration test for assembler matching, encoder bitfields, disassembler pretty-printing, and alias lowering.
- Risks/study notes: this file is effectively the reference matrix for SME tile/vector move encodings; disassembly intentionally normalizes `mova` back to `mov`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/psel-diagnostics.s`
- Purpose: negative tests for predicate select instruction `psel`.
- Important symbols/config: requires predicate element suffix on the indexed source, `w12-w15` base register, and width-specific immediate ranges.
- Dependencies/integration: assembler diagnostics only.
- Risks/study notes: immediate range depends on predicate element width, mirroring tile-lane rules elsewhere in SME.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/psel.s`
- Purpose: positive encoding/disassembly coverage for `psel`.
- Important symbols/config: tests `.b/.h/.s/.d` indexed predicate sources and also accepts `pn*` predicate-as-counter syntax while disassembling back to ordinary `p*`.
- Dependencies/integration: standard MC/object/disassembly checks under `+sme`.
- Risks/study notes: useful for studying width-dependent immediate packing in predicate operations; aliasing from `pn15` to `p15` is explicit.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/rdsvl-diagnostics.s`
- Purpose: negative tests for `rdsvl`.
- Important symbols/config: immediate index must be an integer in `[-32, 31]`; non-immediate operands are rejected with the same range diagnostic.
- Dependencies/integration: assembler diagnostic coverage.
- Risks/study notes: very small file, but it pins the signed immediate range exactly.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/rdsvl.s`
- Purpose: positive tests for `rdsvl` encoding across representative signed immediate extremes.
- Important symbols/config: checks `#0`, `#-1`, upper bound `#31`, lower bound `#-32`, including destination `xzr`.
- Dependencies/integration: MC and objdump feature-gating under SME.
- Risks/study notes: good compact reference for signed immediate encoding layout in this instruction.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/revd-diagnostics.s`
- Purpose: negative tests for `revd`.
- Important symbols/config: restricted predicate must be `p0-p7/m`, element width must remain `.q`, and the instruction is marked incompatible after `movprfx`.
- Dependencies/integration: tests both operand validation and assembler hazard diagnostics.
- Risks/study notes: one diagnostic mentions `sme2p2 or sve2p2` for `/z`, showing parser path overlap and potential wording sensitivity.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/revd.s`
- Purpose: positive tests for `revd z?.q, p?/m, z?.q`.
- Important symbols/config: only `.q` forms are present; checks feature gating, encoding, and unknown disassembly without SME.
- Dependencies/integration: standard MC round-trip pipeline.
- Risks/study notes: the narrow scope suggests `revd` currently has a single legal width/shape in this test subset.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/sclamp-diagnostics.s`
- Purpose: negative tests for scalar clamp vector instruction `sclamp`.
- Important symbols/config: all three Z operands must share width; predicated `movprfx` before `sclamp` is diagnosed as unpredictable.
- Dependencies/integration: assembler semantics and `movprfx` hazard analysis.
- Risks/study notes: complements the positive file by distinguishing valid unpredicated `movprfx` from invalid predicated `movprfx`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/sclamp.s`
- Purpose: positive tests for `sclamp` over `.b/.h/.s/.d`.
- Important symbols/config: includes a compatibility sequence with unpredicated `movprfx z23, z27` before each width form.
- Dependencies/integration: checks instruction encoding plus `movprfx` coexistence in the assembler.
- Risks/study notes: useful as a hazard-model reference; unlike many SME ops here, `sclamp` has no predicate operands itself.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smopa-32.s`
- Purpose: positive tests for 32-bit accumulating signed outer-product `smopa za?.s, ..., z?.b, z?.b`.
- Important symbols/config: gated by `+sme`; covers multiple ZA tiles, predicates, and byte source register combinations.
- Dependencies/integration: encoder/disassembler round-trip and SME gating.
- Risks/study notes: valid accumulator tiles for `.s` are `za0-za3`, a rule enforced by the diagnostics companion.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smopa-64.s`
- Purpose: positive tests for 64-bit `smopa` using halfword inputs into `za?.d`.
- Important symbols/config: requires `-mattr=+sme-i16i64`; sources are `z?.h`, accumulators `za?.d`.
- Dependencies/integration: specifically exercises the separate SME i16i64 feature bit in assembler and disassembler.
- Risks/study notes: this file proves the feature split between base SME and the i16i64 extension.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smopa-diagnostics.s`
- Purpose: negative tests for both `smopa` width families.
- Important symbols/config: validates tile ranges (`za0-za3` for `.s`, `za0-za7` for `.d`), restricted `/m` predicates, and source width matching (`.b` for `.s`, `.h` for `.d`).
- Dependencies/integration: assembler diagnostics under combined `+sme,+sme-i16i64`.
- Risks/study notes: error text alternates between generic invalid operand and invalid element width, so this file also locks matcher precedence.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smops-32.s`
- Purpose: positive tests for signed outer-product subtract/update `smops ... za?.s, z?.b, z?.b`.
- Important symbols/config: same operand structure as `smopa-32.s`, but with `smops` encoding.
- Dependencies/integration: standard encode/disassemble/feature-gate path for base SME.
- Risks/study notes: nearby encodings differ from `smopa` mainly in opcode subfields; the operand matrix is intentionally parallel for regression comparison.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smops-64.s`
- Purpose: positive tests for 64-bit `smops` on `za?.d` with halfword inputs.
- Important symbols/config: uses `+sme-i16i64`; otherwise mirrors the `smopa-64` test structure.
- Dependencies/integration: verifies the i16i64 extension path for the subtract/update variant.
- Risks/study notes: paired with `smopa-64.s`, this file helps isolate opcode differences from matcher differences.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smops-diagnostics.s`
- Purpose: negative tests for `smops`.
- Important symbols/config: same validation axes as `smopa-diagnostics.s`: tile range, restricted predicates, `/m` qualifier, and source width compatibility.
- Dependencies/integration: assembler diagnostics under both SME feature bits.
- Risks/study notes: parallel structure with `smopa-diagnostics.s` suggests both instructions share matcher logic with opcode-specific dispatch.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smstart-diagnostics.s`
- Purpose: negative test for `smstart` operand spelling.
- Important symbols/config: only legal keywords are implied by the positive file (`sm`, `za`, or omitted); arbitrary tokens fail.
- Dependencies/integration: parser diagnostic check.
- Risks/study notes: minimal coverage, mainly guarding keyword matching.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smstart.s`
- Purpose: positive tests for `smstart`.
- Important symbols/config: checks bare `smstart`, explicit `sm`, explicit `za`, and case-insensitive keyword parsing.
- Dependencies/integration: unlike many SME files, this one intentionally assembles even without `+sme` in one `RUN` path and checks identical output.
- Risks/study notes: this implies `smstart/smstop` are treated more like system instructions than feature-hidden mnemonics in the assembler frontend.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smstop-diagnostics.s`
- Purpose: negative keyword test for `smstop`.
- Important symbols/config: invalid trailing operand `foo` must be rejected.
- Dependencies/integration: parser diagnostic only.
- Risks/study notes: same minimal-role structure as `smstart-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smstop.s`
- Purpose: positive tests for `smstop`.
- Important symbols/config: covers no-operand, `sm`, `za`, and uppercase spellings.
- Dependencies/integration: same assemble/disassemble behavior as `smstart.s`, including success without explicit `+sme` in one check path.
- Risks/study notes: together with `smstart.s`, this documents canonical lowercase disassembly and fixed system encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1b-diagnostics.s`
- Purpose: negative tests for SME `st1b`.
- Important symbols/config: accepted tile is `za0{h,v}.b`, selector register `w12-w15`, lane `0-15`, predicate `p0-p7` with no qualifier, and unshifted `x` memory index.
- Dependencies/integration: assembler diagnostic coverage.
- Risks/study notes: contrasts directly with `ld1b-diagnostics.s`: stores reject `/z` and `/m`, which is an easy parser rule to miss.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1b.s`
- Purpose: positive tests for byte tile stores, horizontal and vertical.
- Important symbols/config: covers brace/no-brace aliases, plain predicate form (`pN`), `[xN, xM]` and `[sp]`.
- Dependencies/integration: standard SME MC pipeline with encode/decode and unknown-disassembly checks.
- Risks/study notes: store syntax differs from load syntax only in predicate qualifier and opcode bits, so this file is useful for comparing load/store matcher behavior side by side.
