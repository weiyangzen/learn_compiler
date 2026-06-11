## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssra.s`
Purpose: positive MC regression for `ssra` on `.b/.h/.s/.d`, including min/max immediates and one `movprfx`-preceded case. Config/deps: `llvm-mc`/`llvm-objdump` with `-triple=aarch64`, `+sve2` and `+sme`, `FileCheck` prefixes for mnemonic text, literal encodings, feature-gate error text, and `<unknown>` disassembly without SVE2. Risks/study notes: immediate range is lane-width-dependent and MOVPRFX compatibility is explicitly part of the contract here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssublb-diagnostics.s`
Purpose: negative assembler diagnostics for `ssublb`. It checks rejection of same-width operand forms as `invalid element width` and enforces the post-`movprfx` unpredictability diagnostic, so the file primarily guards parser/semantic validation and exact error wording.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssublb.s`
Purpose: positive encoding/disassembly coverage for widening signed subtract-bottom `ssublb` from `.b->.h`, `.h->.s`, and `.s->.d`. Dependencies are the standard `llvm-mc`/`llvm-objdump`/`FileCheck` pipeline; risks are mostly brittle byte encodings and exact feature-gate text for `sve2 or sme`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssublbt-diagnostics.s`
Purpose: negative tests for indexed top-half widening subtract `ssublbt`. It validates element-width rejection and the rule that following either unpredicated or predicated `movprfx` is diagnosed as unpredictable, which is important for hazard-rule stability.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssublbt.s`
Purpose: positive MC coverage for `ssublbt` across `.h/.s/.d` destinations using top-half source lanes. Integration role is to pin accepted operand shapes, encodings, and fallback `<unknown>` output when disassembling without `+sve2`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssublt-diagnostics.s`
Purpose: negative diagnostics for `ssublt`. It is focused on rejecting invalid same-width forms and preserving the specific `movprfx` unpredictability message, so changes in operand validation or diagnostic text will surface here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssublt.s`
Purpose: positive test for widening signed subtract-top `ssublt` forms and encodings. Standard MC/objdump/FileCheck dependencies apply; study note is that bottom/top variants differ only by opcode bits, so these literals are useful when reading the encoding layout.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssubltb-diagnostics.s`
Purpose: negative diagnostics for `ssubltb`. It verifies invalid element widths and disallows `movprfx` before the instruction, protecting assembler-side hazard analysis for this top/bottom mixed variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssubltb.s`
Purpose: positive regression for `ssubltb` accepted forms and encodings. It integrates with the generic MC test harness to ensure assembly, object emission, and disassembly stay aligned for this mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssubwb-diagnostics.s`
Purpose: negative validation for signed subtract-wide-bottom `ssubwb`. The file locks down width constraints and the `movprfx` incompatibility diagnostic; risk is primarily exact error-string brittleness.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssubwb.s`
Purpose: positive coverage for `ssubwb` widening-subtract-with-wide-destination forms. Important symbols are the three representative lane sizes plus encoding bytes; integration role is feature gating and round-trip disassembly checking.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssubwt-diagnostics.s`
Purpose: diagnostics for `ssubwt`, mirroring `ssubwb` but for top-half behavior. It preserves immediate operand-class rules indirectly via width checks and explicitly guards the `movprfx` hazard path.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssubwt.s`
Purpose: positive regression for `ssubwt` accepted syntax and encodings. Study note: compare opcode bytes with `ssubwb.s`; the low nibble change identifies the top-half variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1b-diagnostics.s`
Purpose: negative diagnostics for non-temporal byte stores `stnt1b`. It covers invalid result vector types, invalid base vector widths, invalid offset forms, restricted predicates `p0..p7`, malformed vector lists, and `movprfx` incompatibility; this is one of the denser semantic validation files.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1b.s`
Purpose: positive MC coverage for `stnt1b` using both shorthand and braced vector-list syntax, with and without explicit `x` offsets, for `.s` and `.d` address/data widths. Unlike many neighboring files it requires `sve2` only, and explicitly rejects `+sme`, so the feature-gate contract matters here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1d-diagnostics.s`
Purpose: diagnostics for non-temporal doubleword store `stnt1d`. It validates result type restrictions, base vector width, invalid register offsets, restricted predicates, vector-list shape, and `movprfx` hazards, pinning a broad slice of parser semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1d.s`
Purpose: positive coverage for `stnt1d` syntax/encoding with optional scalar offset register and braced/unbraced forms. Integration role is the same MC round trip as `stnt1b`, with the notable `requires: sve2` gating.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1h-diagnostics.s`
Purpose: negative tests for non-temporal halfword store `stnt1h`. It exercises operand-kind validation, width restrictions on base vectors, restricted predicates, vector-list rules, and post-`movprfx` unpredictability diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1h.s`
Purpose: positive regression for `stnt1h` on `.s` and `.d` vector arrangements, including optional `x0`/`xzr` offsets and both syntax spellings. Risks are exact encoding bytes and the deliberate rejection of `+sme`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1w-diagnostics.s`
Purpose: diagnostics for non-temporal word store `stnt1w`. It mirrors `stnt1h-diagnostics.s` but for `stnt1w`, preserving operand validation and the exact restricted-predicate and `movprfx` diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1w.s`
Purpose: positive test for `stnt1w` assembly/object/disassembly behavior across `.s` and `.d`, braced/unbraced syntax, and optional scalar offsets. Study note: these `stnt1*` files together encode the accepted addressing family for non-temporal vector stores.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/subhnb-diagnostics.s`
Purpose: negative diagnostics for narrowing subtract-bottom `subhnb`. It rejects invalid same-width operands and enforces the generic `movprfx` unpredictability rule.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/subhnb.s`
Purpose: positive regression for `subhnb` across `.h/.s/.d` destinations from next-wider sources. Important data are the opcode bytes and the fact that both `+sve2` and `+sme` accept the mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/subhnt-diagnostics.s`
Purpose: negative assembler coverage for narrowing subtract-top `subhnt`. It protects width validation and `movprfx` hazard diagnostics for the top-half form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/subhnt.s`
Purpose: positive MC test for `subhnt` accepted forms, encodings, and feature gating. Study note: compare directly with `subhnb.s`; only the opcode selection differs.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/suqadd-diagnostics.s`
Purpose: diagnostics for predicated saturating signed-plus-unsigned add `suqadd`. It checks destination/source register aliasing, equal element sizes, correct `/m` predicate form, and restricted predicate range, which are common rules for many predicated arithmetic instructions in this directory.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/suqadd.s`
Purpose: positive regression for predicated `suqadd` across all element widths plus `movprfx`-compatible sequences. Integration role is to pin mnemonic rendering, encodings, feature gating, and the fact that both predicated and unpredicated `movprfx` lead to accepted follow-up cases here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/tbl-diagnostics.s`
Purpose: negative diagnostics for SVE2 `tbl` with two-register table lists. It validates source index element width, vector-list cardinality and contiguity, suffix consistency, and `movprfx` incompatibility, making it a good reference for table-lookup operand rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/tbl.s`
Purpose: positive test for `tbl` over `.b/.h/.s/.d` using exactly `{ zN, zN+1 }` table lists. Risks are mostly encoding-literal drift and assembler acceptance of the constrained list shape.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/tbx-diagnostics.s`
Purpose: negative diagnostics for `tbx`. It is smaller than `tbl-diagnostics.s`, only checking index element-width mismatches and the post-`movprfx` unpredictability rule.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/tbx.s`
Purpose: positive MC regression for `tbx` over all element widths with same-width operands. Integration role is straightforward encoding and feature-gate coverage for the overwrite-table-lookup variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uaba-diagnostics.s`
Purpose: diagnostics for unsigned absolute-difference accumulate `uaba`. It checks width mismatches and a specific hazard rule: predicated `movprfx` must be rejected with the “suggest using unpredicated movprfx” wording.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uaba.s`
Purpose: positive regression for `uaba` across all widths, plus an allowed unpredicated `movprfx` sequence. Study note: this file contrasts with the diagnostics by showing only unpredicated `movprfx` is compatible.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uabalb-diagnostics.s`
Purpose: negative coverage for widening absolute-difference accumulate-bottom `uabalb`. It protects width checks and the rejection of predicated `movprfx` before the instruction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uabalb.s`
Purpose: positive test for `uabalb` accepted widening forms and one compatible unpredicated `movprfx` case. The file’s role is to tie opcode bytes to bottom-half widening accumulate behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uabalt-diagnostics.s`
Purpose: diagnostics for `uabalt`, the top-half counterpart to `uabalb`. It is focused on width rejection and the predicated-`movprfx` hazard message.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uabalt.s`
Purpose: positive regression for `uabalt` syntax and encodings, with an allowed unpredicated `movprfx` follow-up. Study note: compare its encodings with `uabalb.s` to see the top/bottom opcode distinction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uabdlb-diagnostics.s`
Purpose: negative diagnostics for widening absolute-difference-bottom `uabdlb`. It rejects invalid same-width operands and guards `movprfx` unpredictability wording.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uabdlb.s`
Purpose: positive encoding/disassembly coverage for `uabdlb` from narrow inputs to widened outputs. Dependencies are the standard MC toolchain; risk is mainly byte-literal and feature-gate stability.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uabdlt-diagnostics.s`
Purpose: diagnostics for widening absolute-difference-top `uabdlt`. It mirrors `uabdlb-diagnostics.s`, preserving the same validation rules for the top-half opcode.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uabdlt.s`
Purpose: positive regression for `uabdlt` widening top-half forms. Integration role is to ensure the assembler, emitter, and disassembler all agree on the selected opcode family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uadalp-diagnostics.s`
Purpose: diagnostics for predicated pairwise unsigned add-accumulate-long `uadalp`. It rejects same-width instead of widening source/destination pairs, enforces restricted predicates, and checks the special rule that predicated `movprfx` with a different element size is unpredictable.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uadalp.s`
Purpose: positive coverage for predicated `uadalp` on `.b->.h`, `.h->.s`, `.s->.d`, plus compatible `movprfx` cases. Study note: unlike simple predicated arithmetic, this mnemonic’s movprfx rule is sensitive to source-vs-destination element size.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uaddlb-diagnostics.s`
Purpose: negative validation for unsigned widening add-bottom `uaddlb`. It locks down the usual widening-only element shapes and `movprfx` incompatibility message.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uaddlb.s`
Purpose: positive test for `uaddlb` widening bottom-half forms and exact encodings. It is a basic opcode-regression file in the widening-add family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uaddlt-diagnostics.s`
Purpose: diagnostics for unsigned widening add-top `uaddlt`. It mirrors the bottom-half file and chiefly protects operand-width rejection plus movprfx hazard checking.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uaddlt.s`
Purpose: positive regression for `uaddlt` encodings across the three widening sizes. Study note: these widening add files are useful for mapping low opcode-bit changes between `lb` and `lt`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uaddwb-diagnostics.s`
Purpose: negative diagnostics for unsigned add-wide-bottom `uaddwb`. It enforces the destination being one width wider than the third operand and preserves the `movprfx` unpredictability message.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uaddwb.s`
Purpose: positive coverage for `uaddwb` syntax and encodings across `.h/.s/.d` destinations. Integration role is standard MC round-trip checking for a wide-operand arithmetic opcode.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uaddwt-diagnostics.s`
Purpose: diagnostics for `uaddwt`, the top-half wide add variant. Like neighboring diagnostics files, it is centered on width validation and movprfx hazard stability.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uaddwt.s`
Purpose: positive regression for `uaddwt` accepted forms and opcode bytes. Compare with `uaddwb.s` for the top/bottom encoding split.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uhadd-diagnostics.s`
Purpose: diagnostics for predicated unsigned halving add `uhadd`. It checks destination/source aliasing, matching element widths, `/m` predicate form, and restricted predicate range.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uhadd.s`
Purpose: positive coverage for predicated `uhadd` over all widths, plus accepted `movprfx` sequences. This file is representative of the predicated binary arithmetic template used repeatedly in SVE2 tests.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uhsub-diagnostics.s`
Purpose: negative validation for predicated unsigned halving subtract `uhsub`. It preserves the same structural rules as `uhadd-diagnostics.s`, but for the subtract opcode.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uhsub.s`
Purpose: positive regression for `uhsub` encodings, feature gating, and movprfx compatibility. Study note: the file is valuable for comparing opcode fields against `uhadd.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uhsubr-diagnostics.s`
Purpose: diagnostics for predicated reverse unsigned halving subtract `uhsubr`. It checks the standard aliasing, width, and predicate restrictions for this arithmetic form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uhsubr.s`
Purpose: positive MC coverage for `uhsubr`, including movprfx-allowed follow-ups. Integration role is to distinguish reverse-subtract opcode selection from plain `uhsub`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umaxp-diagnostics.s`
Purpose: diagnostics for predicated unsigned pairwise max `umaxp`. It protects destination/source aliasing, same-width operands, `/m` predicates, and restricted predicate registers.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umaxp.s`
Purpose: positive regression for predicated `umaxp` on all widths plus accepted `movprfx` sequences. The file pins both the normal and p0-specific encoding variants.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uminp-diagnostics.s`
Purpose: negative diagnostics for predicated unsigned pairwise min `uminp`. It mirrors `umaxp-diagnostics.s` and mainly guards shared parser and semantic checks.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uminp.s`
Purpose: positive coverage for `uminp` syntax, encodings, and movprfx compatibility. Study note: comparing with `umaxp.s` isolates the opcode delta between min and max pairwise reductions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umlalb-diagnostics.s`
Purpose: diagnostics for unsigned widening multiply-accumulate-long bottom `umlalb`, in both vector and indexed-lane forms. It checks indexed source register range, lane bounds, legal widening width combinations, and rejects predicated `movprfx` before either form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umlalb.s`
Purpose: positive regression for `umlalb` vector and indexed-lane encodings, plus compatible unpredicated `movprfx` sequences. This file is especially useful for studying lane-index encoding because it includes `[7]` for `.h` and `[1]` for `.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umlalt-diagnostics.s`
Purpose: diagnostics for `umlalt`, the top-half widening multiply-accumulate-long form. It mirrors the bottom-half file’s lane-range, register-range, width, and movprfx checks.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umlalt.s`
Purpose: positive coverage for `umlalt` vector and indexed forms, with explicit `movprfx` compatibility examples. Study note: compare its indexed encodings directly with `umlalb.s` to see the top-half opcode change.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umlslb-diagnostics.s`
Purpose: diagnostics for unsigned widening multiply-subtract-long bottom `umlslb`. It validates lane/register bounds, widening width rules, and predicated-`movprfx` rejection for both full-vector and indexed forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umlslb.s`
Purpose: positive regression for `umlslb` encodings in vector and indexed forms, plus allowed unpredicated `movprfx` examples. Integration role is to pin the subtract-long opcode family parallel to `umlalb`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umlslt-diagnostics.s`
Purpose: diagnostics for `umlslt`, the top-half multiply-subtract-long variant. It preserves the same validation matrix as `umlslb-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umlslt.s`
Purpose: positive MC coverage for `umlslt` across vector and indexed forms with exact encodings. Study note: together with `umlslb.s`, this file shows how top/bottom variants map into adjacent opcode values.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umulh-diagnostics.s`
Purpose: negative tests for high-half unsigned multiply `umulh`. It only needs to guard invalid width combinations and generic movprfx incompatibility.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umulh.s`
Purpose: positive regression for `umulh` over all element widths. Unlike many widening ops it is same-width, so the main study value is its simple opcode progression and standard `sve2 or sme` gating.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umullb-diagnostics.s`
Purpose: diagnostics for widening unsigned multiply-long bottom `umullb`, including indexed-lane forms. It checks indexed source register constraints, lane bounds, valid widening element pairs, and movprfx unpredictability.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umullb.s`
Purpose: positive regression for `umullb` vector and indexed-lane syntax and encodings. Integration role is to keep the widening multiply-long bottom forms stable across assembly and disassembly.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umullt-diagnostics.s`
Purpose: diagnostics for top-half widening unsigned multiply-long `umullt`. It mirrors the same lane-range, width, and movprfx checks as `umullb-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umullt.s`
Purpose: positive MC coverage for `umullt` in vector and indexed forms. Study note: the indexed encodings make a good comparison point against `umullb.s` and the accumulate/subtract-long families.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqadd-diagnostics.s`
Purpose: diagnostics for predicated unsigned saturating add `uqadd`. It enforces destination/source aliasing, equal widths, correct `/m` predicate mode, and restricted predicate range.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqadd.s`
Purpose: positive regression for predicated `uqadd` across widths and accepted movprfx sequences. It serves as the unsigned counterpart to `suqadd.s`, with its own opcode bytes pinned.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqrshl-diagnostics.s`
Purpose: negative validation for predicated unsigned saturating rounded variable shift-left `uqrshl`. It protects the common predicated arithmetic rules: destination/source aliasing, element-size matching, and `/m` restricted predicates.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqrshl.s`
Purpose: positive coverage for `uqrshl` on all widths, plus allowed movprfx sequences. Study note: compare with `uqshl.s` and `uqrshlr.s` to separate rounding vs non-rounding and reverse variants.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqrshlr-diagnostics.s`
Purpose: diagnostics for reverse `uqrshlr`. It is structurally identical to `uqrshl-diagnostics.s`, guarding the same operand and predicate rules for the reverse-shift opcode.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqrshlr.s`
Purpose: positive regression for `uqrshlr` encodings and movprfx compatibility. Integration role is to pin reverse saturating rounded shift behavior in the predicated arithmetic group.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqrshrnb-diagnostics.s`
Purpose: diagnostics for narrowing unsigned saturating rounded shift-right bottom `uqrshrnb`. It checks per-width immediate ranges, rejects non-widening source/destination width pairs, and disallows following `movprfx`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqrshrnb.s`
Purpose: positive test for `uqrshrnb` on `.h->.b`, `.s->.h`, `.d->.s` with boundary immediates. `llvm-objdump --no-print-imm-hex` is important here so FileCheck can match decimal immediates predictably.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqrshrnt-diagnostics.s`
Purpose: diagnostics for top-half `uqrshrnt`. It mirrors the bottom-half file’s immediate-range, width, and movprfx checks.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqrshrnt.s`
Purpose: positive regression for `uqrshrnt` accepted narrowing forms and encodings. Study note: this and `uqrshrnb.s` differ mainly in top/bottom opcode selection.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqshl-diagnostics.s`
Purpose: dense diagnostics for `uqshl`, covering both variable-shift and immediate-shift forms. It validates immediate ranges by lane width, destination/source aliasing, width matching, restricted `/m` predicates, and both vector-shift and immediate-shift error paths.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqshl.s`
Purpose: positive coverage for both predicated register-shift and predicated immediate-shift `uqshl` forms, plus compatible movprfx sequences for each. This is a key reference file because it exercises two syntax families under one mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqshlr-diagnostics.s`
Purpose: diagnostics for reverse predicated unsigned saturating shift-left `uqshlr`. It protects the usual aliasing, width, and restricted-predicate rules for the reverse form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqshlr.s`
Purpose: positive regression for `uqshlr` accepted forms and movprfx compatibility. Integration role is to keep reverse-shift opcode selection distinct from `uqshl`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqshrnb-diagnostics.s`
Purpose: diagnostics for narrowing unsigned saturating shift-right bottom `uqshrnb`. It checks immediate ranges, widening-only element pairings, and the generic movprfx incompatibility diagnostic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqshrnb.s`
Purpose: positive MC test for `uqshrnb` across widening sizes with boundary immediates. Important configuration is `--no-print-imm-hex` so disassembly matches the decimal immediates under FileCheck.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqshrnt-diagnostics.s`
Purpose: diagnostics for top-half narrowing unsigned saturating shift-right `uqshrnt`. It mirrors the bottom-half checks and preserves the movprfx hazard wording.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqshrnt.s`
Purpose: positive regression for `uqshrnt` encodings at the valid immediate maxima for each lane size. Study note: together with `uqshrnb.s`, it documents the narrowing immediate encoding pattern.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqsub-diagnostics.s`
Purpose: diagnostics for predicated unsigned saturating subtract `uqsub`. It validates destination/source aliasing, same element widths, and restricted `/m` predicates.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqsub.s`
Purpose: positive regression for `uqsub` on all widths plus accepted movprfx sequences. Its integration role matches the rest of the predicated arithmetic family, but with unsigned saturating-subtract opcode bytes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqsubr-diagnostics.s`
Purpose: negative diagnostics for reverse unsigned saturating subtract `uqsubr`. It protects the same predicate and width rules as `uqsub-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqsubr.s`
Purpose: positive test for `uqsubr` accepted syntax, encodings, and movprfx-compatible follow-ups. Study note: compare with `uqsub.s` to isolate the reverse-subtract opcode delta.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqxtnb-diagnostics.s`
Purpose: diagnostics for narrowing unsigned saturating extract-bottom `uqxtnb`. It rejects unsupported same-width element pairings and disallows both predicated and unpredicated `movprfx` before the instruction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqxtnb.s`
Purpose: positive regression for `uqxtnb` on `.h->.b`, `.s->.h`, and `.d->.s`. It is a compact opcode/feature-gate file for the bottom narrowing extract form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqxtnt-diagnostics.s`
Purpose: diagnostics for top-half unsigned saturating extract `uqxtnt`. It mirrors `uqxtnb-diagnostics.s`, preserving width validation and movprfx hazard diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqxtnt.s`
Purpose: positive MC coverage for `uqxtnt` narrowing top-half forms and exact encodings. Study note: only the top/bottom opcode field changes relative to `uqxtnb.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/urecpe-diagnostics.s`
Purpose: diagnostics for predicated reciprocal estimate `urecpe` as exercised here. It rejects non-`/m` predicates, restricted predicates outside `p0..p7`, and non-`.s` element widths; notably one rejection path expects an `instruction requires: sme2p2 or sve2p2` message.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/urecpe.s`
Purpose: positive regression for `urecpe z?.s, p?/m, z?.s` plus compatible predicated and unpredicated `movprfx` sequences. Integration role is to pin the currently accepted `.s` predicated form and its encoding.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/urhadd-diagnostics.s`
Purpose: diagnostics for predicated unsigned rounded halving add `urhadd`. It checks aliasing, element-width equality, `/m` predicates, and restricted predicate registers.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/urhadd.s`
Purpose: positive regression for `urhadd` over all widths with accepted movprfx follow-ups. This is another member of the standard predicated binary-arithmetic template family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/urshl-diagnostics.s`
Purpose: diagnostics for predicated unsigned rounded variable shift `urshl`. It protects the common arithmetic constraints: matching destination/source register, equal widths, and `/m` restricted predicates.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/urshl.s`
Purpose: positive coverage for `urshl` encodings and movprfx-compatible forms across all widths. Study note: compare with `uqrshl.s` to separate saturating from non-saturating rounded shift behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/urshlr-diagnostics.s`
Purpose: diagnostics for reverse predicated rounded shift `urshlr`. It mirrors `urshl-diagnostics.s`, protecting the same operand and predicate invariants.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/urshlr.s`
Purpose: positive regression for `urshlr` syntax, encodings, and movprfx compatibility. Integration role is mainly opcode distinction from `urshl`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/urshr-diagnostics.s`
Purpose: diagnostics for predicated immediate unsigned rounded shift-right `urshr`. It checks lane-width-based immediate ranges, destination/source aliasing, width matching, and restricted `/m` predicates.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/urshr.s`
Purpose: positive test for `urshr` on all widths using boundary immediates, plus compatible movprfx cases. `--no-print-imm-hex` matters because the test keys on decimal immediate spelling in disassembly.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ursqrte-diagnostics.s`
Purpose: diagnostics for predicated reciprocal square-root estimate `ursqrte` as exercised here. It rejects non-`/m` predicates, out-of-range restricted predicates, and any width other than `.s`, similar to `urecpe-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ursqrte.s`
Purpose: positive regression for the accepted `.s` predicated `ursqrte` form, with both predicated and unpredicated `movprfx` sequences. Integration role is to keep this estimate instruction’s syntax and encoding stable within the MC layer.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ursra-diagnostics.s`
Purpose: diagnostics for unsigned rounding shift-right-and-accumulate `ursra`. It validates per-width immediate ranges, rejects mismatched source widths, and specifically forbids predicated `movprfx` before the instruction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ursra.s`
Purpose: positive MC coverage for `ursra` over all widths at boundary immediates, plus an allowed unpredicated `movprfx` sequence. Study note: compare with `usra.s` and `ssra.s` for unsigned vs signed vs rounded accumulate opcode families.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ushllb-diagnostics.s`
Purpose: diagnostics for unsigned shift-left-long bottom `ushllb`. It checks lane-width-dependent immediate ranges, rejects invalid same-width forms, and disallows both predicated and unpredicated `movprfx` before the instruction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ushllb.s`
Purpose: positive regression for `ushllb` across widening sizes with minimum and maximum immediates. Important configuration is decimal immediate disassembly via `--no-print-imm-hex`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ushllt-diagnostics.s`
Purpose: diagnostics for top-half unsigned shift-left-long `ushllt`. It mirrors the bottom-half file’s immediate bounds, width restrictions, and movprfx hazard rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ushllt.s`
Purpose: positive MC coverage for `ushllt` accepted widening/immediate forms. Study note: compare with `ushllb.s` to see how the top-half selector changes the opcode bytes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/usqadd-diagnostics.s`
Purpose: diagnostics for predicated unsigned-plus-signed saturating add `usqadd`. It guards aliasing, equal-width operands, correct `/m` predicates, and restricted predicate range.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/usqadd.s`
Purpose: positive regression for `usqadd` on all widths plus accepted movprfx sequences. It is the operand-order counterpart to `suqadd.s`, with its own fixed opcode bytes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/usra-diagnostics.s`
Purpose: diagnostics for unsigned shift-right-and-accumulate `usra`. It checks immediate bounds, rejects mismatched source widths, and disallows predicated `movprfx` before the instruction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/usra.s`
Purpose: positive test for `usra` across `.b/.h/.s/.d` with min/max immediates, plus a compatible unpredicated `movprfx` sequence. Study note: the encoding family is closely parallel to `ursra.s` but without rounding.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/usublb-diagnostics.s`
Purpose: diagnostics for widening unsigned subtract-bottom `usublb`. It preserves width rejection and the generic movprfx unpredictability message for this widening subtract family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/usublb.s`
Purpose: positive regression for `usublb` on `.b->.h`, `.h->.s`, and `.s->.d`. Integration role is basic opcode/feature-gate coverage for the unsigned widening subtract-bottom mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/usublt-diagnostics.s`
Purpose: diagnostics for widening unsigned subtract-top `usublt`. It mirrors `usublb-diagnostics.s` and protects the same semantic checks for the top-half opcode.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/usublt.s`
Purpose: positive test for `usublt` accepted forms and encodings. Study note: these unsigned widening subtract files align structurally with the signed `ssubl*` counterparts.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/usubwb-diagnostics.s`
Purpose: diagnostics for unsigned subtract-wide-bottom `usubwb`. It rejects invalid same-width forms and preserves the post-`movprfx` unpredictability diagnostic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/usubwb.s`
Purpose: positive regression for `usubwb` syntax and encodings across `.h/.s/.d` destinations. Integration role is to pin the wide-destination unsigned subtract-bottom opcode family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/usubwt-diagnostics.s`
Purpose: diagnostics for unsigned subtract-wide-top `usubwt`. It mirrors the bottom-half file, guarding width constraints and movprfx hazard wording.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/usubwt.s`
Purpose: positive MC coverage for `usubwt` widening-wide top-half forms. Study note: compare with `usubwb.s` to see the top/bottom opcode switch in the final nibble pattern.
