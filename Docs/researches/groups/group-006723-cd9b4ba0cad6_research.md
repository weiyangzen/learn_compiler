## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sumlall.s`
- Purpose: exhaustive MC test for `sumlall` SME2 encodings and disassembly across scalar-indexed and grouped-vector forms.
- Important symbols/config: `RUN` lines exercise assembly, disassembly, round-trip through raw encodings, feature gating with `-mattr=+sme2`, and fallback `<unknown>` output when disassembling with `-mattr=-sme2`. `CHECK-INST`, `CHECK-ENCODING`, `CHECK-ERROR`, and `CHECK-UNKNOWN` are the main assertions.
- Visible instruction space: tests plain indexed forms like `za.s[w8, 0:3], z0.b, z0.b[0]`, grouped `vgx2` and `vgx4` source lists, optional omission of explicit `vgx2`/`vgx4` in source syntax, wrapped register ranges such as `{z31.b - z2.b}`, and lane-indexed grouped forms.
- Dependencies/integration: depends on LLVM AArch64 SME2 assembler/parser, encoder/decoder, objdump pretty-printer, and canonical printer behavior for vector list normalization.
- Risks: large hand-written matrix is good for regression detection but brittle to formatting/canonical spelling changes; it mostly proves positive cases and feature gating, not malformed operands.
- Study notes: useful as a map of operand-class boundaries for `sumlall`: ZA tile slice selection, source element width `.b`, grouped list cardinality, canonical expansion of wrapped ranges, and implicit normalization of omitted `vgxN`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sunpk-diagnostics.s`
- Purpose: negative parser/semantic test for `sunpk`.
- Important symbols/config: single `RUN` uses `not llvm-mc ... -mattr=+sme2` and `FileCheck` to verify exact diagnostics.
- Covered failures: bad vector-list size, bad alignment/multiplicity for two-register lists, mismatched element widths between destination and source lists, and invalid suffix combinations.
- Dependencies/integration: tied to AArch64 assembler diagnostics text; it validates operand-class checking rather than encoding.
- Risks: exact message text is part of the contract here, so diagnostic wording changes will break the test; coverage is narrow and focused on list validation.
- Study notes: shows the assembler distinguishes generic `invalid operand for instruction` from richer list-shape errors like “expected list with 2 consecutive SVE vectors...”.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sunpk.s`
- Purpose: positive encoding/disassembly test for SME2 `sunpk` unpack/sign-extend forms.
- Important symbols/config: standard assemble/disassemble/round-trip harness with `+sme2`; `CHECK-UNKNOWN` verifies opcodes are unknown without SME2.
- Visible instruction space: single-source unpack from `.b->.h`, `.h->.s`, `.s->.d`, plus grouped-list forms from two input vectors into four output vectors.
- Dependencies/integration: exercises parser, encoder, decoder, and canonical printer for vector-list spellings such as `{z0.h - z1.h}` printing as `{ z0.h, z1.h }`.
- Risks: only valid cases are covered; it assumes current printer normalization and exact opcode bytes.
- Study notes: this file is a compact reference for how `sunpk` scales element width and how grouped source/destination list sizes relate.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/suvdot-diagnostics.s`
- Purpose: negative test for unsigned-by-signed vector dot-product `suvdot`.
- Important symbols/config: `not llvm-mc` plus `FileCheck` verifies parser and semantic diagnostics under `+sme2`.
- Covered failures: out-of-range tile-slice immediate `[0,7]`, invalid ZA select register outside `w8..w11`, invalid 4-vector list cardinality/alignment, wrong ZA suffix (`za.h` instead of `.s`), invalid `vgx2` grouping, and out-of-range byte lane `[0,3]`.
- Dependencies/integration: validates SME2-specific operand validation in the assembler frontend.
- Risks: no positive opcode coverage here; diagnostic text coupling is high.
- Study notes: this file makes the operand contract very explicit for `suvdot`: `za.s`, `vgx4`, 4-byte-vector list, `w8..w11`, and byte lanes `0..3`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/suvdot.s`
- Purpose: positive encoding/disassembly coverage for `suvdot`.
- Important symbols/config: standard SME2 MC harness with `CHECK-INST`/`CHECK-ENCODING`; optional omission of explicit `vgx4` is normalized back into printed assembly.
- Visible instruction space: only `za.s[...]` forms are shown, always with four `.b` source vectors and a byte lane-indexed third operand; multiple tile offsets and register combinations are enumerated.
- Dependencies/integration: exercises opcode encoding, disassembler, canonical printer, feature gating, and raw-encoding round-trip.
- Risks: printer spelling changes or lane-format changes would break many checks; only `.s` accumulation form is present.
- Study notes: compare with `svdot.s` to see the same structural operand model but different signedness semantics and opcode fields.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/svdot-diagnostics.s`
- Purpose: negative test for signed vector dot-product `svdot`.
- Important symbols/config: same `not llvm-mc` + `FileCheck` pattern as other diagnostics files.
- Covered failures: out-of-range slice immediate, bad select register, invalid list length/alignment, wrong ZA suffix (`za.b` when `.s` expected), and illegal grouping (`vgx2` where the tested form expects `vgx4`).
- Dependencies/integration: validates operand checking for both `.s` and `.d`-family `svdot` syntax.
- Risks: sensitive to exact diagnostic phrasing; it does not cover lane-range errors here, unlike `suvdot-diagnostics.s`.
- Study notes: this file is useful for understanding that `svdot` has multiple operand families, but the visible diagnostics emphasize the 4-vector byte-source form and ZA suffix rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/svdot.s`
- Purpose: broad positive test matrix for SME2 `svdot`, including several element-width and accumulator-width families.
- Important symbols/config: requires `-mattr=+sme2,+sme-i16i64`, so some forms depend on both SME2 and SME i16/i64 support. Standard round-trip and unknown-opcode checks are present.
- Visible instruction space: `za.s` with `vgx2` halfword sources and halfword lanes, `za.s` with `vgx4` byte sources and byte lanes, and `za.d` with `vgx4` halfword sources. Both scalar-vector and vector-list/vector-list forms are covered, plus canonicalization of omitted `vgxN`.
- Dependencies/integration: stresses parser/encoder/decoder for many operand classes, wrapped register ranges, list normalization, and feature-bit interaction.
- Risks: this is one of the densest files in the subset; duplication makes it comprehensive but hard to maintain, and exact printed canonical forms are part of the assertion surface.
- Study notes: treat this as the reference grid for `svdot` operand families. The opcode field changes correlate with accumulator width (`za.s` vs `za.d`), source element width (`.h` vs `.b`), and whether the third operand is a single vector, indexed lane, or vector list.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uclamp-diagnostics.s`
- Purpose: negative tests for `uclamp`.
- Important symbols/config: uses `not llvm-mc` with `+sme2`; checks exact diagnostics.
- Covered failures: invalid vector-list size/alignment and mismatched suffix widths between destination list and scalar source operands.
- Dependencies/integration: tied to operand validation for the packed vector-list form of `uclamp`.
- Risks: compact coverage; only two error classes are asserted.
- Study notes: shows `uclamp` expects paired destination lists and scalar operands with matching element widths.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uclamp.s`
- Purpose: positive tests for unsigned clamp across all visible element widths and list sizes.
- Important symbols/config: standard SME2 MC harness with round-trip checks.
- Visible instruction space: two-register and four-register destination/source lists for `.h`, `.s`, `.d`, and `.b`, with two scalar/vector operands providing clamp bounds.
- Dependencies/integration: exercises encoding and disassembly of element-width-dependent opcodes plus canonical vector-list formatting.
- Risks: highly repetitive, which improves coverage but makes the file fragile to formatting churn; no negative cases here.
- Study notes: good reference for how the same ternary pattern scales uniformly across widths and 2-register vs 4-register list groupings.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ucvtf-diagnostics.s`
- Purpose: negative tests for `ucvtf` grouped conversion.
- Important symbols/config: `not llvm-mc` under `+sme2`; diagnostic text is checked exactly.
- Covered failures: bad vector-list counts, bad starting-register alignment for 2-register groups, mismatched source/destination list lengths, and wrong register suffix classes.
- Dependencies/integration: validates grouped-list parsing for conversion instructions rather than arithmetic.
- Risks: exact wording dependence; only `.s` forms are visible.
- Study notes: demonstrates that `ucvtf` accepts paired or 4-wide grouped lists and enforces matching element types/list shapes strictly.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ucvtf.s`
- Purpose: positive encoding/disassembly tests for `ucvtf`.
- Important symbols/config: standard SME2 MC harness; no extra feature flags beyond `+sme2`.
- Visible instruction space: 2-register and 4-register `.s` list-to-list conversions, including canonical printing of compact range syntax.
- Dependencies/integration: hits parser, encoder, decoder, and canonical pretty-printing for grouped SVE lists.
- Risks: narrow semantic scope because only `.s` outputs are represented in the visible file.
- Study notes: among these files, this is one of the simplest examples of pure list-to-list SME2 syntax without ZA tile operands.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/udot-diagnostics.s`
- Purpose: negative test suite for unsigned dot-product `udot`.
- Important symbols/config: `not llvm-mc` with `+sme2`; diagnostics are asserted literally.
- Covered failures: select register outside `w8..w11`, select offset outside `[0,7]`, out-of-range lane index `[0,3]`, and restricted vector-register violations for indexed operands (`z0..z15` constraint).
- Dependencies/integration: validates the front-end restrictions for several `udot` operand families.
- Risks: no explicit vector-list cardinality diagnostics here; this file complements, rather than replaces, positive form coverage in `udot.s`.
- Study notes: the presence of restricted-ZPR errors is important because many indexed SME2 forms deliberately limit the indexed source register bank.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/udot.s`
- Purpose: extremely broad positive coverage for SME2 `udot` across most operand families visible in this subset.
- Important symbols/config: requires `-mattr=+sme2,+sme-i16i64`; uses the standard MC/objdump/round-trip harness. `CHECK-INST` also verifies canonicalization of shorthand list syntax into normalized printed forms.
- Visible instruction space: `za.s` and `za.d` accumulators; `vgx2` and `vgx4`; halfword and byte source element types; direct vector, indexed-lane, and vector-list/vector-list variants; single-list and paired-list operands; wrapped register ranges such as `{z31.h - z2.h}` and shorthand omissions of explicit `vgxN`.
- Dependencies/integration: this is a high-value integration test for AArch64 SME2 parser, feature gating, encoder/decoder tables, canonical printer, and object disassembly.
- Risks: because the file is massive and repetitive, maintenance cost is high and failures may be noisy; exact output spelling is heavily locked in.
- Study notes: this is the best study artifact in the subset for understanding SME2 operand taxonomy. Read it by grouping on accumulator width first (`za.s` vs `za.d`), then on element width (`.h` vs `.b`), then on source style (plain vector, lane-indexed, grouped-list, grouped-list-to-grouped-list).

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umax-diagnostics.s`
- Purpose: negative tests for `umax`.
- Important symbols/config: simple `not llvm-mc` diagnostics harness.
- Covered failures: malformed destination/source vector lists, misaligned two-register list starts, invalid restricted scalar source register (`z0..z15` only), and wrong suffix on the restricted source register.
- Dependencies/integration: checks parser-side validation for three-operand vector-list max instructions.
- Risks: exact diagnostic strings may change; coverage is intentionally narrow.
- Study notes: `umax` shares the same structural validation pattern as `umin`, so this file is a near-mirror with different mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umax.s`
- Purpose: positive encoding/disassembly matrix for unsigned maximum on grouped vectors.
- Important symbols/config: standard SME2 MC harness; unknown-opcode checks confirm SME2 gating.
- Visible instruction space: `.h`, `.s`, `.d`, and `.b` element widths; 2-register and 4-register destination/source lists; third operand as either a single restricted vector or a matching grouped vector list.
- Dependencies/integration: validates encoder/decoder behavior and canonical printer formatting for grouped vector-list arithmetic without ZA operands.
- Risks: highly repetitive and tightly coupled to pretty-print spacing; only positive cases are present.
- Study notes: compare with `umin.s` to isolate the opcode-bit differences between unsigned max and min while holding operand structure constant.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umin-diagnostics.s`
- Purpose: negative tests for `umin`.
- Important symbols/config: same `not llvm-mc` pattern as `umax-diagnostics.s`.
- Covered failures: invalid list shape, misaligned starting register for a paired list, invalid restricted scalar source register, and suffix mismatch on that restricted register.
- Dependencies/integration: parser/semantic validation for grouped unsigned minimum instructions.
- Risks: message-string sensitivity and intentionally limited scope.
- Study notes: essentially the diagnostic twin of `umax-diagnostics.s`; good for confirming shared operand rules across related mnemonics.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umin.s`
- Purpose: positive MC test matrix for unsigned minimum on grouped vectors.
- Important symbols/config: standard SME2 assemble/disassemble/round-trip harness.
- Visible instruction space: same structural families as `umax.s`: `.h/.s/.d/.b`, 2-register and 4-register grouped operands, single restricted vector third operand, and grouped third-operand forms.
- Dependencies/integration: covers parser, encoder/decoder, and canonical printing for the `umin` opcode family.
- Risks: repetitive matrix means strong coverage but higher brittleness; changes in canonical list formatting would cascade.
- Study notes: the operand model is identical to `umax`; the encoded bytes differ in the opcode field, making these two files useful paired references.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umlal-diagnostics.s`
- Purpose: negative tests for `umlal`.
- Important symbols/config: `not llvm-mc` with `+sme2`; checks both generic and precise semantic diagnostics.
- Covered failures: invalid vector-list sizes for grouped forms, invalid restricted indexed vector register (`z0..z15`), select-register range violations (`w8..w11`), invalid ZA slice notation like `4:8` or `10:12`, wrong ZA suffix (`za.b` instead of `.s`), and out-of-range lane indices `[0,7]`.
- Dependencies/integration: validates one of the more complex SME2 operand grammars, combining ZA slices, grouped lists, restricted indexed vectors, and lane operands.
- Risks: this file only covers malformed cases; positive encoding behavior must be inferred from other instruction families or separate tests not shown here.
- Study notes: the diagnostics reveal the shape of `umlal` syntax clearly: ZA `.s` tile slices, `w8..w11` selectors, grouped `vgx2`/`vgx4` source lists, and indexed halfword lanes constrained to `0..7`.
