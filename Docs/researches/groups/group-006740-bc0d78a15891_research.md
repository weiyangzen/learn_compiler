## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilege-diagnostics.s`
Negative MC test for `whilege`. It validates operand parsing failures for mixed/illegal scalar register classes (`xzr` with `sp`/`w0`, `w0` with `x0`) and for a predicate missing an element suffix (`p15`). Depends on `llvm-mc` plus `FileCheck` under `-triple=aarch64 -mattr=+sve2`.

Integration role: locks assembler diagnostics for SVE2 `whilege` operand typing. Risk/study note: diagnostics are string-sensitive; coverage is narrow but intentionally targets register-width mismatches and predicate form validation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilege.s`
Positive/feature-gating test for `whilege` encodings across `.b/.h/.s/.d` and 32-bit vs 64-bit scalar forms. Important checks: `CHECK-INST`, exact bytes in `CHECK-ENCODING`, rejection without SVE2/SME, object round-trip via `llvm-objdump`, and `<unknown>` output when disassembling without `+sve2`.

Dependencies/integration: `llvm-mc`, `llvm-objdump`, `FileCheck`, features `+sve2` and `+sme`. Study note: this file is mainly an ABI/encoding contract; it shows `whilege` is shared between SVE2 and SME and that element suffix and GPR width both affect opcode fields.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilegt-diagnostics.s`
Negative test for `whilegt`, mirroring `whilege-diagnostics.s`. It checks invalid scalar register combinations and invalid predicate syntax without a lane suffix.

Integration role: keeps AArch64 MC diagnostics stable for the `whilegt` parser. Risk: only parser-side failures are covered, not semantic edge cases beyond operand class checking.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilegt.s`
Encoding/disassembly/feature-gating test for `whilegt`. It exercises `.b/.h/.s/.d`, both `x*` and `w*` scalar forms, verifies exact bytes, and confirms the instruction is unavailable without `+sve2` or `+sme`.

Study note: compare this file with `whilege.s`; the structure is identical and the opcode delta is visible in the low byte. Integration-wise it anchors MC encoding tables and objdump decoding for this specific compare flavor.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilehi-diagnostics.s`
Negative test for `whilehi`. It asserts register-width rejection and invalid predicate register formatting using `llvm-mc` diagnostic matching.

Integration role: parser/diagnostic coverage for another SVE2 while-compare mnemonic. Risk: error text brittleness is high because the checks match full diagnostic wording.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilehi.s`
Positive test for `whilehi` instruction encodings, feature requirements, object disassembly, and unknown-decoding fallback. Important knobs are `-mattr=+sve2`, `+sme`, and negative disassembly with `-mattr=-sve2`.

Study note: the file demonstrates the same operand matrix as the other `while*` tests, so it is useful for spotting opcode-family regularity across condition variants. Integration role is MC encoding-table regression coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilehs-diagnostics.s`
Negative diagnostic coverage for `whilehs`. It checks illegal scalar operand combinations and missing predicate element suffixes.

Integration/study note: this is one of a repeated family of narrow parser tests; value comes from ensuring each mnemonic is wired to the same operand validator and produces the expected error path.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilehs.s`
Positive encoding test for `whilehs` over all lane sizes and scalar widths. It verifies assembly, byte encoding, round-trip disassembly, feature gating, and `<unknown>` behavior when SVE2 is disabled.

Risk: because the file is pure golden-output testing, it will catch opcode-table regressions but not deeper execution semantics. Study note: compare its encodings to `whilehi.s` to understand condition-bit changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilerw-diagnostics.s`
Negative test for `whilerw`. It rejects `sp`, mixed `x`/`w` widths, and even `w0,w0`, implying the mnemonic specifically requires 64-bit scalar sources.

Integration role: assembler operand-class enforcement for a less common while-instruction form. Study note: unlike `whilege/gt/hi/hs`, there is no separate predicate-format check here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilerw.s`
Positive encoding test for `whilerw` using only `x30, x30` across `.b/.h/.s/.d`. It covers exact encoding bytes, SVE2/SME gating, objdump round-trip, and unknown decoding without SVE2.

Study note: this file reveals that `whilerw` is size-polymorphic in the predicate suffix but fixed to 64-bit scalar operands. Integration role is encoding-table validation for this specialized mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilewr-diagnostics.s`
Negative test for `whilewr`, parallel to `whilerw-diagnostics.s`. It locks rejection of `sp`, mixed-width GPRs, and 32-bit forms.

Risk/study note: because only bad cases are present, the intended operand contract is inferred from the paired positive test. Integration role is parser diagnostics for the `whilewr` mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilewr.s`
Positive test for `whilewr` encodings with `x30` sources and all predicate element sizes. It verifies assembly bytes, objdump output, feature requirements, and `<unknown>` decoding when `-sve2` is used.

Study note: compare against `whilerw.s`; the family differs mainly by opcode bits. This is ABI/binary-tooling relevant because it fixes exact instruction bytes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/xar-diagnostics.s`
Negative test for `xar`. It checks immediate ranges by element size (`[1,8]`, `[1,16]`, `[1,32]`, `[1,64]`), element-width matching across operands, and the special movprfx hazard after predicated `movprfx`.

Integration role: covers both parser validation and post-parse unpredictability diagnostics. Study note: the movprfx check is especially important because it tests instruction-combination rules, not just standalone syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/xar.s`
Positive encoding test for `xar` across `.b/.h/.s/.d` min/max immediates, plus compatibility with unpredicated `movprfx`. It uses `--no-print-imm-hex` for stable objdump output and checks feature gating for `+sve2` or `+sme`.

Integration role: validates assembler, disassembler, and byte encoding of an immediate-bearing SVE2 instruction. Study note: min/max immediate examples expose how lane width scales the accepted immediate domain.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/addqv-diagnostics.s`
Negative diagnostic test for `addqv`, a reduction-to-NEON-vector instruction. It checks restricted predicates `p0..p7` without suffix, destination type restrictions (`v` register only, not `z`), and destination/source element-width matching.

Integration role: SVE2p1 parser validation for reduction instructions with mixed SVE/AdvSIMD register classes. Risk: only invalid forms are tested here; semantics rely on the paired positive file.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/addqv.s`
Positive test for `addqv` across `v*.16b/.8h/.4s/.2d`, predicates `p0..p7`, and `z` source widths. It validates `+sve2p1` and `+sme2p1`, exact encoding bytes, unknown decoding without those features, and re-disassembly from raw encoding.

Study note: this file documents the instruction’s mixed register model clearly: result in `v`, mask in restricted `p`, source in `z`. Integration role: MC encoding and extension-gating coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesd-diagnostics.s`
Negative parser test for SVE AES decrypt rounds. It validates vector-list shapes (`x2` vs `x4`, alignment of first vector, matching element types), second-source lane width (`q` only), lane index `[0,3]`, and the requirement that source/destination register lists match.

Integration role: high-value operand-shape coverage for complex list syntax. Study note: the custom error strings around list alignment are useful clues to the underlying operand matcher rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesd.s`
Positive encoding test for `aesd` with 2-vector and 4-vector register lists plus `z?.q[lane]` scalarized source. It depends on `+sve-aes2` and either `+sve2p1` or `+ssve-aes`; checks exact bytes, feature errors, objdump, and re-encoding stability.

Integration role: validates new SVE AES instruction encodings and their extension interactions. Risk/study note: the feature string matrix is subtle here, so this file doubles as documentation of extension composition.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesdimc-diagnostics.s`
Negative diagnostic coverage for `aesdimc`, structurally identical to `aesd-diagnostics.s`. It checks vector-list size/alignment/type, `q` lane width, lane range, and destination/source list matching.

Study note: this and the other AES diagnostics files are mostly parser-contract tests around sophisticated operand shapes rather than arithmetic semantics. Integration role: prevent regressions in the operand matcher for AES inverse mix-columns forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesdimc.s`
Positive encoding/feature test for `aesdimc`, covering x2/x4 vector lists and `q` lane selection. It uses the same re-disassembly pattern as other SVE2p1 files and depends on `+sve-aes2,+sve2p1` or `+ssve-aes`.

Integration role: exact-byte regression coverage for inverse mix-columns AES instructions in the MC layer. Study note: compare opcodes with `aesd.s` to see the family relationship.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aese-diagnostics.s`
Negative parser test for `aese`. It repeats the AES vector-list validation matrix: legal consecutive list sizes, alignment, `q` lane source width, lane index range, and source/destination list equality.

Risk: custom diagnostics make this test fragile to wording changes, but that is intentional for assembler UX. Integration role: guards operand parsing for the encrypt-round variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aese.s`
Positive encoding test for `aese`, with 2-vector and 4-vector forms and `z?.q[index]` source lanes. It verifies exact bytes, extension requirements, objdump output, and re-encode stability.

Study note: this is the encrypt-round sibling of `aesd.s`; together they document the opcode family and extension dependencies. Integration role is MC assembler/disassembler golden testing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesemc-diagnostics.s`
Negative test for `aesemc`, same operand-pattern coverage as `aese-diagnostics.s` and `aesdimc-diagnostics.s`. It validates list structure, lane width/index, and matching source/destination lists.

Integration role: parser diagnostics for encrypt-round plus mix-columns form. Study note: the list-alignment rules show that register-list operands are not arbitrary ranges; they encode structure into the opcode.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesemc.s`
Positive encoding file for `aesemc`. It tests x2 and x4 register-list forms, lane-indexed `q` sources, required features, unknown decoding without support, and encoding round-trip.

Risk/study note: the family of AES tests is repetitive by design; that redundancy is important because each mnemonic has separate opcode-table entries even when the operand grammar is shared.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/andqv-diagnostics.s`
Negative test for `andqv`, another SVE2p1 reduction into `v`. It checks restricted predicates, invalid destination register classes, and invalid element-width pairings.

Integration role: validates the mixed `v`/`p`/`z` operand contract. Study note: these `*qv` diagnostics all share the same parser rules, so differences are mostly in opcode selection.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/andqv.s`
Positive encoding test for `andqv` over `.16b/.8h/.4s/.2d`. It verifies exact bytes, `+sve2p1`/`+sme2p1` support, object disassembly, unknown decoding without those features, and re-assembly from raw bytes.

Integration role: MC encoding-table regression test for bitwise reduction. Study note: compare with `addqv.s` and `eorqv.s` to isolate opcode-field changes while operand grammar stays constant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfadd-diagnostics.s`
Negative test for BFloat16 `bfadd`. It checks restricted predicates (`p0..p7`, merging only), element-width constraints to `.h`, and the movprfx unpredictability rule for the unpredicated form after predicated `movprfx`.

Integration role: operand and hazard validation for `+sve-b16b16` instructions. Study note: this family is feature-gated by `sve-b16b16` even when assembled under `+sve2` or `+sme2`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfadd.s`
Positive encoding coverage for `bfadd` in both predicated and unpredicated forms, including legal `movprfx` fusion patterns. Important configuration: `+sve-b16b16` paired with either `+sve2` or `+sme2`.

Integration role: exact-byte and round-trip coverage for BF16 arithmetic instructions. Risk/study note: the paired `movprfx` examples document allowed instruction adjacency, which is easy to regress in assembler validation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfclamp-diagnostics.s`
Negative test for `bfclamp`. It only checks element-width mismatches, confirming the instruction is strictly `.h`-typed.

Integration role: minimal parser validation for a simple BF16 clamp opcode. Study note: absence of predicate or movprfx hazards here reflects a simpler operand shape than `bfadd/bfmul`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfclamp.s`
Positive encoding/feature test for `bfclamp`, including a preceding `movprfx z23, z31` example and regular `.h` register forms. Depends on `+sve-b16b16` with `+sve2` or `+sme2`.

Integration role: encoding-table coverage for a simple ternary BF16 instruction. Study note: this file is a good minimal reference for the plain non-predicated BF16 syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmax-diagnostics.s`
Negative test for `bfmax`. It validates restricted merge predicates, rejects `/z` forms and non-`.h` widths.

Integration role: parser validation for BF16 max. Risk: one diagnostic intentionally says “invalid operand” rather than “invalid element width,” so callers should not assume uniform wording across failures.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmax.s`
Positive encoding file for predicated `bfmax`, with legal `movprfx` patterns and representative low/high register cases. Uses `+sve-b16b16` with both SVE2 and SME2 test matrices.

Study note: structurally identical to `bfmin/bfmaxnm/bfminnm`; only opcode bits differ. Integration role is golden-byte regression coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmaxnm-diagnostics.s`
Negative diagnostic file for `bfmaxnm`. It checks the same restricted predicate and width rules as `bfmax-diagnostics.s`.

Integration role: parser regression coverage for NaN-min/max variant mnemonics. Study note: most value here is confirming each mnemonic is bound to the right opcode-specific parser entry.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmaxnm.s`
Positive encoding/round-trip test for `bfmaxnm`, with predicated forms and allowed `movprfx` adjacency. Feature requirement remains `+sve-b16b16`.

Study note: compare with `bfmax.s` to see opcode variation for NaN behavior while syntax stays constant. Integration role: exact encoding contract for the MC layer.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmin-diagnostics.s`
Negative test for `bfmin`, again covering restricted merge predicates, rejecting `/z`, and invalid `.s` widths.

Integration role: parser and diagnostic stability for BF16 min. Risk/study note: wording is intentionally verified, so parser refactors must preserve user-facing diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmin.s`
Positive encoding file for `bfmin`, including `movprfx` examples, exact bytes, unknown decoding without `sve-b16b16`, and round-trip disassembly.

Study note: this is the min counterpart to `bfmax.s`; paired reading helps map opcode-bit assignments within the BF16 arithmetic group.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfminnm-diagnostics.s`
Negative diagnostic test for `bfminnm`. It mirrors `bfmaxnm-diagnostics.s` with restricted predicate and width validation.

Integration role: keeps NaN-min variant parsing stable. Study note: these concise diagnostics files are mostly about extension-enabled parser tables rather than encoding logic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfminnm.s`
Positive encoding/feature-gating test for `bfminnm`, with predicated forms, `movprfx` compatibility, and exact bytes.

Integration role: MC regression coverage for BF16 min-number semantics. Study note: the opcode differs from `bfmin.s`, but the assembler contract is otherwise identical.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmla-diagnostics.s`
Negative test for BF16 multiply-accumulate. It checks lane index range `[0,7]`, restricted lane-source registers `z0.h..z7.h`, width constraints, and the predicated-movprfx unpredictability rule.

Integration role: valuable because it covers both scalar-lane and full-vector operand variants plus adjacency hazards. Study note: restricted lane-source register bank is an important encoding constraint, not just syntax sugar.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmla.s`
Positive encoding coverage for `bfmla` in lane form (`z?.h[imm]`) and predicated vector form, with legal `movprfx` sequences. Requires `+sve-b16b16`; tests both `+sve2` and `+sme2`.

Integration role: locks opcode bytes for two operand encodings under one mnemonic. Study note: the file is a compact map of BF16 fused-multiply forms available in MC.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmls-diagnostics.s`
Negative test for BF16 multiply-subtract. It mirrors `bfmla-diagnostics.s`: lane range, restricted lane-source register bank, width rules, and predicated movprfx hazard.

Integration role: parser and hazard regression coverage. Study note: the symmetry with `bfmla` makes it easy to spot whether a change accidentally affects only one mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmls.s`
Positive encoding test for `bfmls`, covering both lane and predicated-vector forms, legal `movprfx`, feature gating, unknown decoding, and round-trip disassembly.

Study note: compare to `bfmla.s`; operand grammar is shared while arithmetic opcode fields change. Integration role: exact-byte MC contract.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmlslb-diagnostics.s`
Negative test for `bfmlslb`, a widening BF16 multiply-subtract long bottom-half form. It checks lane index range `[0,7]`, rejects out-of-class lane source registers, and enforces result/source width pairing (`z*.s` destination with `.h` sources).

Integration role: parser validation for widening BF16 forms introduced with SVE2p1/SME2. Study note: unlike `bfmla/bfmls`, this file has no predicate or movprfx rules because the syntax is simpler.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmlslb.s`
Positive encoding/feature-gating test for `bfmlslb` in both full-vector and lane forms. It is enabled by `+sve2p1` or `+sme2`, uses `movprfx` examples, and checks exact bytes and unknown decoding without support.

Integration role: encoding-table coverage for widening BF16 long-bottom operations. Study note: `.s` destination plus `.h` sources is the key structural detail.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmlslt-diagnostics.s`
Negative test for `bfmlslt`, the long-top counterpart. It enforces lane range, register-class restrictions, and `.s <- .h,.h` width pairing.

Integration role: parser validation for the top-half variant. Study note: paired with `bfmlslb`, it documents the same grammar with a different opcode selection.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmlslt.s`
Positive encoding test for `bfmlslt`, again covering full-vector and indexed-lane forms with feature gating under `+sve2p1` or `+sme2`.

Integration role: MC encoding regression test for widening BF16 long-top operations. Study note: comparing `bfmlslb.s` and `bfmlslt.s` exposes the opcode bit that selects bottom vs top half.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmul-diagnostics.s`
Negative test for `bfmul`. It checks restricted merging predicates, rejects `/z`, enforces `.h` element widths, and validates the movprfx hazard for unpredicated forms.

Integration role: parser and adjacency-rule coverage for BF16 multiply. Risk/study note: this family distinguishes allowed unpredicated `movprfx zN, zM` from hazardous predicated `movprfx`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmul.s`
Positive encoding coverage for `bfmul` in indexed-lane, predicated vector, and unpredicated vector forms. It uses both `+sve2,+sve-b16b16` and `+sme2,+sve-b16b16` matrices and checks round-trip disassembly.

Integration role: broad MC coverage for one of the richer BF16 mnemonics. Study note: this file is useful for seeing the three BF16 multiply syntax families in one place.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfsub-diagnostics.s`
Negative test for `bfsub`, covering restricted merge predicates, width mismatches, and movprfx hazard after predicated `movprfx`.

Integration role: parser stability for BF16 subtraction. Study note: same contract shape as `bfadd`, making these files a good pair for opcode-only deltas.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfsub.s`
Positive encoding/feature test for `bfsub`, with predicated and unpredicated forms plus legal `movprfx` sequences. Exact bytes and unknown-decoding behavior are checked.

Integration role: BF16 arithmetic opcode regression coverage. Study note: the file demonstrates that predicated and unpredicated forms are distinct encodings, not just syntax aliases.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/cntp-diagnostics.s`
Negative test for `cntp` using predicate-as-counter registers `pn*`. It checks invalid pattern operands (`vlx1` rejected here), missing PN suffix, and invalid 32-bit destination register type.

Integration role: parser validation for a new SVE2p1/SME2 counter instruction. Study note: PN registers behave differently from ordinary `p` predicates and require suffixes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/cntp.s`
Positive encoding file for `cntp`, covering `pn*.b/.h/.s/.d`, valid patterns `vlx2` and `vlx4`, and 64-bit destinations including `xzr`. It checks feature gating for `+sve2p1` or `+sme2`, bytes, objdump, and re-disassembly.

Integration role: exact-byte coverage for predicate-count operations. Study note: the suffix on `pn` changes element size, while the pattern operand changes the scaling mode.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/directive-arch-negative.s`
Negative test for `.arch` feature toggling. It proves enabling then disabling `sve2p1`, `sve-b16b16`, or `sve-aes2` makes `sclamp`, `bfadd`, and `aesdimc` reject with the corresponding feature error.

Integration role: assembler directive semantics, not instruction encoding. Study note: useful for understanding that `.arch` mutates per-file feature state used by subsequent parsing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/directive-arch.s`
Positive test for `.arch` enabling of `sve2p1`, `sve-b16b16`, and `sve-aes2`. It assembles representative instructions and checks pretty-printed output.

Integration role: verifies directive-driven feature activation paths. Risk: it only tests success cases for a few mnemonics, so broader directive interactions live elsewhere.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/directive-arch_extension-negative.s`
Negative counterpart for `.arch_extension`. It disables `sve2p1`, `sve-b16b16`, and `sve-aes2` after enabling them and verifies the right feature errors.

Integration role: ensures `.arch_extension` state changes match `.arch` behavior. Study note: this file is about frontend feature bookkeeping, not opcode parsing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/directive-arch_extension.s`
Positive `.arch_extension` test enabling `sve2p1`, `sve-b16b16`, and `sve-aes2` before assembling representative instructions.

Integration role: directive acceptance and feature propagation coverage. Study note: together with the negative file, this documents the extension-state model the assembler exposes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/dupq-diagnostics.s`
Negative test for `dupq`. It checks lane ranges per element size (`b/h/s/d`) and rejects mismatched destination/source element widths.

Integration role: parser validation for lane-broadcast-from-128-bit-quad forms. Study note: the allowed lane counts reveal the operation is tied to a fixed 128-bit source segment.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/dupq.s`
Positive encoding file for `dupq` across `.b/.h/.s/.d` with representative lane indices. It depends on `+sve2p1` or `+sme2p1`, validates exact bytes, unknown decoding without support, and re-disassembly.

Integration role: MC encoding coverage for quad-lane duplication. Study note: lane count shrinks with element size because the source is conceptually one 128-bit quad.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/eorqv-diagnostics.s`
Negative test for `eorqv`, checking restricted predicates, invalid destination register class, and element-width mismatches.

Integration role: parser validation for another reduction-to-`v` instruction. Study note: its structure matches `addqv/andqv`, so the main difference is opcode selection.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/eorqv.s`
Positive encoding/feature test for `eorqv` across all supported element sizes. It verifies bytes, objdump output, unknown decoding when disabled, and re-encoding stability.

Integration role: exact-byte regression test for XOR reduction. Study note: comparing `andqv.s` and `eorqv.s` is a clean way to study this opcode subgroup.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/extq-diagnostics.s`
Negative test for `extq`. It validates the byte immediate range `[0,15]` and confirms only `.b` element width is legal.

Integration role: parser coverage for a byte-oriented quad extract. Study note: unlike general `ext`, this form is explicitly quad-scoped and byte-only.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/extq.s`
Positive encoding test for `extq z?.b, z?.b, z?.b, #imm`, with legal `movprfx`, min/mid/max immediates, feature gating, and re-disassembly.

Integration role: exact-byte coverage for the new quad extract form. Study note: the immediate is byte-counted, which explains the `.b`-only restriction seen in diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/faddqv-diagnostics.s`
Negative test for floating reduction `faddqv`. It enforces restricted predicates, `v`-only destinations, and matching FP element widths between destination and `z` source.

Integration role: parser validation for FP `*qv` reductions. Study note: unlike integer `addqv`, valid widths are FP-centric `.h/.s/.d`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/faddqv.s`
Positive encoding file for `faddqv` across `.8h/.4s/.2d`, with restricted predicates and `v` destinations. It checks `+sve2p1` or `+sme2p1`, exact bytes, unknown decoding, and re-encoding.

Integration role: MC regression coverage for floating reduction add. Study note: the repeated structure across `fmax*qv/fmin*qv` makes this a template for the group.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fclamp-diagnostics.s`
Negative test for `fclamp`. It rejects element-width mismatches between destination and sources.

Integration role: simple parser validation for FP clamp. Study note: no predicates or immediates are involved, so width consistency is the whole contract here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fclamp.s`
Positive encoding/feature test for `fclamp` in `.h/.s/.d` forms, including legal `movprfx`. It requires `+sve2p1` or `+sme2`, checks exact bytes, unknown decoding, and re-disassembly.

Integration role: encoding-table coverage for FP clamp across widths. Study note: the presence of both SVE2p1 and SME2 gating is a recurring pattern for many new arithmetic forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fdot-diagnostics.s`
Negative test for `fdot`. It checks lane index range `[0,3]` for `.h` lane sources and rejects invalid destination/source width combinations.

Integration role: parser validation for floating dot-product forms. Study note: `.s <- .h,.h` is the key widening pattern, with a smaller lane range than BF16 lane ops.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fdot.s`
Positive encoding/feature test for `fdot` in vector and indexed-lane forms, plus legal `movprfx`. It requires `+sve2p1` or `+sme2` and checks bytes, disassembly, unknown decoding, and round-trip stability.

Integration role: exact-byte coverage for FP dot-product instructions. Study note: the file clearly separates whole-vector and lane-selected encodings under one mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/feature-sve2p1-implies-sve2.s`
Tiny feature implication test proving `+sve2p1` also enables baseline SVE2 instructions by assembling `cmla` under `+sve2p1` only.

Integration role: feature lattice validation rather than instruction-specific testing. Study note: this guards extension-dependency modeling in the target feature system.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fmaxnmqv-diagnostics.s`
Negative test for `fmaxnmqv`, covering restricted predicates, destination register class, and FP element-width matching.

Integration role: parser validation for FP reduction max-number. Study note: same grammar as `faddqv`, different opcode semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fmaxnmqv.s`
Positive encoding file for `fmaxnmqv` across `.h/.s/.d` reductions into `v`. It verifies bytes, extension gating, unknown decoding, and re-encoding.

Integration role: exact-byte regression test for the max-number reduction opcode family. Study note: pairing with `fmaxqv.s` isolates NaN-handling opcode differences.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fmaxqv-diagnostics.s`
Negative test for `fmaxqv`, checking restricted predicates, destination register class, and invalid element width combinations.

Integration role: parser coverage for FP maximum reduction. Risk: diagnostics are duplicated across the family, so consistency matters if parser code is shared.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fmaxqv.s`
Positive encoding/feature test for `fmaxqv` across `.8h/.4s/.2d`. It uses the standard SVE2p1/SME2p1 assembly-disassembly matrix.

Integration role: exact encoding contract for FP maximum reduction. Study note: these `*qv` tests are primarily about opcode tables and feature bits, not operand diversity.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fminnmqv-diagnostics.s`
Negative test for `fminnmqv`. It validates restricted predicates, `v`-only destination type, and matching FP widths.

Integration role: parser diagnostics for FP min-number reduction. Study note: same operand grammar as the other FP `qv` reductions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fminnmqv.s`
Positive encoding coverage for `fminnmqv`, with bytes, feature errors, disassembly, and unknown decoding checks across `.h/.s/.d`.

Integration role: MC regression test for min-number reduction opcodes. Study note: the family symmetry here makes opcode regressions easy to localize.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fminqv-diagnostics.s`
Negative diagnostic file for `fminqv`. It checks restricted predicates, destination class, and element-width compatibility.

Integration role: parser stability for floating minimum reductions. Study note: one of the repeated `qv` grammar tests; differences are semantic/opcode-level, not structural.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fminqv.s`
Positive encoding test for `fminqv` across `.8h/.4s/.2d`. It follows the same SVE2p1/SME2p1 assembly-disassembly and unknown-decoding pattern as sibling files.

Integration role: exact-byte contract for FP minimum reductions. Study note: useful as the plain-min counterpart to `fminnmqv.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1b-diagnostics.s`
Negative test for `ld1b` with predicate-as-counter `pn8..pn15`. It validates vector-list shapes (`x2`/`x4`, alignment), requires `/z` predication, rejects non-counter predicates, and checks immediate-index multiples/range for `mul vl`.

Integration role: parser coverage for new structured-load forms. Study note: the immediate constraint depends on list width, which is why errors mention multiples of 4.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1b.s`
Positive encoding file for `ld1b` in `x2` and `x4` list forms, with register-offset and `mul vl` addressing. It checks exact bytes, `+sve2p1` or `+sme2` gating, objdump, and unknown decoding.

Integration role: MC encoding-table coverage for structured byte loads with PN counters. Study note: this file is a good reference for the addressing variants accepted by these new loads.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1d-diagnostics.s`
Negative parser test for `ld1d`, parallel to `ld1b-diagnostics.s` but with `.d` lists and `lsl #3` scaled register offsets. It validates vector-list shape, PN counter register restrictions, `/z` predication, and `mul vl` immediate constraints.

Integration role: structured-load operand validation at 64-bit element width. Study note: scaling in the address syntax tracks element size.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1d.s`
Positive encoding/feature test for `ld1d` in x2/x4 list forms, register-offset addressing with `lsl #3`, and `mul vl` immediates. It verifies bytes, disassembly, and unknown behavior without support.

Integration role: exact-byte coverage for structured doubleword loads. Study note: the file pairs cleanly with `ld1b.s/ld1h.s/ld1w.s` to show how only the scale/opcode changes across widths.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1d_q-diagnostics.s`
Negative test for scalar-list `ld1d {zN.q}`. It enforces restricted predicates `p0..p7`, rejects bad predication forms, and checks `mul vl` immediate range `[-8,7]`.

Integration role: parser validation for the `q`-suffixed single-register load form, distinct from PN-counter structured loads. Study note: this is a plain `p` predicate, not `pn`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1d_q.s`
Positive encoding test for `ld1d {zN.q}` with register-offset and `mul vl` addressing. It also shows the syntax alias without braces (`ld1d z23.q, ...`) normalizes to the braced form in disassembly.

Integration role: MC encoding and pretty-printer coverage for single-quad loads. Study note: the alias normalization is the most interesting behavior beyond raw bytes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1h-diagnostics.s`
Negative parser test for `ld1h`, matching the `ld1b/ld1d/ld1w` pattern: vector-list validation, PN counter restriction to `pn8..pn15`, required `/z`, and list-width-dependent immediate constraints.

Integration role: structured halfword load operand validation. Study note: register-offset addressing uses `lsl #1`, again reflecting element size.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1h.s`
Positive encoding file for `ld1h` in x2/x4 forms with scaled register offset and `mul vl` addressing. It checks exact bytes, objdump output, and feature gating under `+sve2p1` or `+sme2`.

Integration role: exact-byte regression coverage for structured halfword loads. Study note: good comparative reference against the byte/word/dword structured-load siblings.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1q-diagnostics.s`
Negative test for `ld1q` gather-like addressing from `z?.d` plus optional `x` offset. It enforces restricted `p0..p7`, rejects wrong operand ordering (`[x0, z0.d]`), rejects `sp` as the GPR offset, and requires `.d` on the vector base register.

Integration role: parser validation for a more unusual vector-base addressing mode. Study note: this syntax is distinct from the scalar-base `ld1*_q` forms above.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1q.s`
Positive encoding test for `ld1q {zN.q}, p?/z, [zM.d, xK]` and `[zM.d]`. It verifies exact bytes, disassembly, unknown decoding without `+sve2p1`, and raw-byte round-trip.

Integration role: MC coverage for vector-base quad loads. Study note: the address base lives in a `z*.d` vector register, which is the key semantic difference from ordinary loads.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1w-diagnostics.s`
Negative test for `ld1w`, structurally the same as `ld1b/ld1h/ld1d` but using `.s` lists and `lsl #2`. It validates vector-list shape, PN counters, predication mode, and `mul vl` immediate multiples/range.

Integration role: structured word-load operand validation. Study note: immediate constraints again depend on 2-register vs 4-register list width.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1w.s`
Positive encoding test for `ld1w` x2/x4 structured loads with scaled register offset and `mul vl` addressing. It checks exact bytes, feature gating under `+sve2p1` or `+sme2`, and unknown decoding without support.

Integration role: exact-byte regression coverage for structured word loads. Study note: one of a tightly parallel quartet with `ld1b/h/d`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1w_q-diagnostics.s`
Negative test for `ld1w {zN.q}`. It enforces restricted predicates `p0..p7`, rejects invalid predication forms, and checks `mul vl` immediate range `[-8,7]`.

Integration role: parser validation for the quad-word single-register load form. Study note: this is the word-sized sibling of `ld1d_q-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1w_q.s`
Positive encoding file for `ld1w {zN.q}` with register-offset and `mul vl` addressing, plus alias normalization from unbraced syntax in disassembly.

Integration role: exact-byte and pretty-printer coverage for single-quad word loads. Study note: compare with `ld1d_q.s`; the main surface difference is address scaling.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld2q-diagnostics.s`
Negative test for `ld2q` tuple loads. It checks restricted predicates, rejects bad predication, and validates `mul vl` immediate must be a multiple of 2 within `[-16,14]`.

Integration role: parser coverage for tuple-size-aware immediate scaling. Study note: the immediate constraint is tied to tuple width, not element size alone.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld2q.s`
Positive encoding test for `ld2q {zA.q, zB.q}` with register-offset and `mul vl` addressing. It verifies bytes, disassembly, feature gating under `+sve2p1` or `+sme2p1`, and unknown decoding.

Integration role: MC regression coverage for 2-register quad tuple loads. Study note: wraparound register tuples like `{z31.q, z0.q}` are explicitly tested.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld3q-diagnostics.s`
Negative parser test for `ld3q`. It mirrors `ld2q-diagnostics.s` but with a multiple-of-3 immediate constraint in range `[-24,21]`.

Integration role: validates tuple-size-specific addressing rules for 3-register quad loads. Study note: this file is mostly about immediate scaling semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld3q.s`
Positive encoding test for `ld3q {zA.q-zC.q}` with register-offset and `mul vl` addressing, including wraparound tuple cases. It checks exact bytes, gating, objdump, and unknown decoding.

Integration role: exact-byte coverage for 3-register quad tuple loads. Study note: the disassembler collapses consecutive tuples to range syntax when possible.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld4q-diagnostics.s`
Negative test for `ld4q`. It validates restricted predicates and an immediate that must be a multiple of 4 in `[-32,28]`.

Integration role: parser coverage for the widest tuple-quad load in this subset. Study note: immediate scaling expands with tuple width, matching the structured-load family pattern.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld4q.s`
Positive encoding/feature test for `ld4q {zA.q-zD.q}` with register-offset and `mul vl` addressing, including wraparound tuple examples. It verifies bytes, disassembly, unknown decoding, and SVE2p1/SME2p1 gating.

Integration role: exact-byte regression coverage for 4-register quad tuple loads. Study note: together with `ld2q/ld3q`, it documents the tuple-immediate scaling rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1b-diagnostics.s`
Negative test for non-temporal structured byte loads `ldnt1b`. It matches `ld1b-diagnostics.s`: vector-list validity, PN counter restriction, `/z` predication, and list-width-based `mul vl` immediate constraints.

Integration role: parser validation for non-temporal load variants. Study note: only the mnemonic/opcode changes from `ld1b`; operand grammar is intentionally reused.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1b.s`
Positive encoding file for `ldnt1b` in x2/x4 list forms with register-offset and `mul vl` addressing. It checks bytes, disassembly, feature gating, and unknown decoding.

Integration role: exact-byte regression coverage for non-temporal byte structured loads. Study note: compare with `ld1b.s` to see opcode differences while syntax remains identical.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1d-diagnostics.s`
Negative parser test for non-temporal doubleword structured loads `ldnt1d`. It checks vector-list shape, PN counter restrictions, `/z` predication, and immediate multiples/range.

Integration role: operand-validation coverage for the non-temporal dword load variant. Study note: this is a grammar twin of `ld1d-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1d.s`
Positive encoding/feature test for `ldnt1d` in x2/x4 list forms, with `lsl #3` register offset and `mul vl` addressing. It verifies exact bytes, objdump output, and unknown decoding when the feature is absent.

Integration role: exact-byte MC contract for non-temporal structured dword loads. Study note: read alongside `ldnt1b.s` to separate operand grammar from width-specific encoding bits.
