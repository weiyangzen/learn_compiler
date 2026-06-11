## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smlall.s`
- Purpose: exhaustive MC regression for `smlall` encodings, disassembly, feature gating, and round-trip re-disassembly.
- Key configuration: every RUN line uses `llvm-mc`/`llvm-objdump` with `-triple=aarch64`; this instruction set is gated by `+sme2,+sme-i16i64`, and negative checks verify rejection without SME2 plus `<unknown>` disassembly when objdump lacks SME2.
- Coverage: direct register forms, indexed-lane forms, `za.s` from `.b` sources, `za.d` from `.h` sources, `vgx2` and `vgx4` vector-list forms, list-vs-range syntax aliases, and list-to-list forms. `CHECK-INST` also documents canonical pretty-printing of brace lists and implied `vgx` forms.
- Dependencies/integration: depends on LLVM MC parser, AArch64 SME2 encoder/decoder, `FileCheck`, `sed`, and objdump feature dispatch. This is a high-volume opcode-table regression for the assembler/disassembler surface.
- Risks/study notes: the file is highly repetitive and likely table-generated or hand-expanded; maintenance risk is copy/paste drift. It is strong on valid-form breadth but contains no operand-diagnostic coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smlsl-diagnostics.s`
- Purpose: negative parser/validator coverage for `smlsl`.
- Key configuration: `not llvm-mc ... -mattr=+sme2` with `FileCheck` against exact diagnostic strings and source echo lines.
- Coverage: invalid vector list shapes, restricted indexed-vector register failures (`z0.h..z15.h` expected), invalid vector select register range (`w8..w11`), invalid select offsets, invalid matrix suffix (`za.s` required), and lane bounds checks (`[0, 7]`).
- Dependencies/integration: exercises assembler-side operand validation only; no objdump or round-trip path.
- Risks/study notes: diagnostics are matched verbatim, so wording changes in the assembler will break tests even if behavior stays correct. Useful as a map of operand constraints for `smlsl`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smlsl.s`
- Purpose: positive MC regression for `smlsl` instruction encodings and canonical disassembly.
- Key configuration: gated only by `+sme2`; RUN lines cover assembly, objdump disassembly, unknown disassembly without SME2, and byte-stream round-tripping.
- Coverage: `za.s` forms with `.h` operands, plain register operands, indexed-lane operands, `vgx2` and `vgx4` vector-list forms, and list-to-list forms. Alternate range syntax is normalized in `CHECK-INST`.
- Dependencies/integration: ties together MC parser, encoder, decoder, and feature checks for one SME2 opcode family.
- Risks/study notes: broad positive coverage, but only for the visible `za.s`/`.h` family in this file. The selected offsets (`0:1`, `2:3`, `4:5`, `6:7`, `10:11`, `14:15`) implicitly document legal slice shapes.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smlsll-diagnostics.s`
- Purpose: negative validation coverage for `smlsll`, including SME2+`sme-i16i64` specific rules.
- Key configuration: `not llvm-mc` with `-mattr=+sme2,+sme-i16i64`; `FileCheck` matches detailed operand error text.
- Coverage: malformed vector lists, wrong vector-count diagnostics, invalid restricted indexed registers, invalid `w` selector range, invalid selector offset format, wrong matrix suffix (`.d` expected in the failing sample), and byte-lane bounds (`[0, 15]`).
- Dependencies/integration: assembler/parser diagnostics only; this complements the large positive matrix in `smlsll.s`.
- Risks/study notes: exact message matching is brittle but valuable because the errors encode operand-shape rules, especially the stricter offset-format message for wide accumulators.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smlsll.s`
- Purpose: exhaustive positive regression for `smlsll` encodings, disassembly, and feature gating.
- Key configuration: requires `+sme2,+sme-i16i64`; RUN lines mirror the `smlall` structure with assembly, disassembly, unknown decoding, and byte-stream round-trip.
- Coverage: direct and indexed forms for `za.s` from `.b` inputs and `za.d` from `.h` inputs, plus `vgx2`/`vgx4` vector-list forms and list-to-list forms. Range-list aliases are checked against canonical printed forms.
- Dependencies/integration: stresses the AArch64 SME2 encoder/decoder tables and feature plumbing across `llvm-mc` and `llvm-objdump`.
- Risks/study notes: like `smlall.s`, this is dense and repetitive, so maintenance errors are a real risk. The file is strong for valid encodings but relies on the separate diagnostics file for invalid cases.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smopa-diagnostics.s`
- Purpose: negative validation tests for `smopa`.
- Key configuration: `not llvm-mc ... -mattr=+sme2`; checks both diagnostic text and echoed source line.
- Coverage: invalid tile operand (`za8.s`), invalid predicate mode (`p0/z`), restricted predicate register range (`p0..p7` only), invalid matrix suffix (`za[0-3].s` expected), and mixed vector element widths.
- Dependencies/integration: assembler-side operand checks for SME2 tile outer-product syntax.
- Risks/study notes: small but targeted; it documents the narrow tile range and predicate restrictions more clearly than the positive file does.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smopa.s`
- Purpose: positive MC regression for `smopa` encoding and disassembly.
- Key configuration: `+sme2` only; RUN lines cover encoding, disassembly, feature rejection, unknown decoding without SME2, and byte-stream round-trip.
- Coverage: `smopa za[0-3].s, p?/m, p?/m, z?.h, z?.h` across varied tile IDs, predicate pairs, and source registers, including upper-numbered Z registers.
- Dependencies/integration: validates the SME2 tile/predicate/vector operand path end-to-end through assembler and disassembler.
- Risks/study notes: only the visible `.s` tile with `.h` source-element form is covered here. The test is concise compared with the SML* files, so it is easier to maintain but less combinatorially exhaustive.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smops-diagnostics.s`
- Purpose: negative validation coverage for `smops`, parallel to `smopa-diagnostics.s`.
- Key configuration: `not llvm-mc ... -mattr=+sme2`; `FileCheck` verifies exact error wording.
- Coverage: invalid tile, invalid predicate mode, invalid restricted predicate register, invalid matrix suffix, and mismatched source element widths.
- Dependencies/integration: assembler diagnostics for a second SME2 tile opcode variant.
- Risks/study notes: near-duplicate structure with `smopa-diagnostics.s`; useful for ensuring opcode-specific parsing does not accidentally share incorrect validator behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smops.s`
- Purpose: positive MC regression for `smops` encoding/disassembly.
- Key configuration: same test harness pattern as `smopa.s`, gated by `+sme2`.
- Coverage: `za[0-3].s` destinations, `p0..p7/m` predicate operands, and `.h` vector sources across low and high register numbers. The checked encodings differ from `smopa`, so this file anchors a separate opcode family.
- Dependencies/integration: end-to-end assembler/objdump coverage for the `smops` SME2 instruction.
- Risks/study notes: structurally similar to `smopa.s`; the main regression value is opcode differentiation, not syntax differentiation.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqcvt-diagnostics.s`
- Purpose: negative diagnostic coverage for `sqcvt` vector-list syntax.
- Key configuration: `not llvm-mc ... -mattr=+sme2`; only assembler diagnostics are exercised.
- Coverage: invalid vector-list lengths/shapes, alignment/consecutiveness requirements for 4-vector lists, incompatible list element types, and invalid destination element width.
- Dependencies/integration: parser/validator coverage for list-form conversion syntax; no encoding or disassembly checks are present in this prompt subset.
- Risks/study notes: this file documents operand-shape rules more than opcode behavior. Since there is no matching positive file here, it only guards failure modes, not successful canonical encodings.
