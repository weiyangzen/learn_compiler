## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmul.s`
Purpose: positive MC/disassembly coverage for SVE `fmul` forms: predicated immediate (`#0.5`, `#2.0`), indexed-lane, predicated vector, and unpredicated vector. Important symbols/configuration: shared `RUN` lines drive `llvm-mc`, `llvm-objdump`, `FileCheck`, plus feature gating via `-mattr=+sve`/`+sme` and unknown-decoding checks with `--mattr=-sve`; MOVPRFX sequences explicitly test legal prefix pairing. Integration role: regression guard for AArch64 SVE encoding, pretty-print normalization, feature requirements, and disassembler fallbacks. Risks/study notes: immediate spellings are normalized (`0.500...` -> `0.5`), so printer changes ripple here; this file covers several operand classes, so encoding-table edits can break many checks at once.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmulx-diagnostics.s`
Purpose: negative parser/validator coverage for `fmulx`. Important checks enforce tied destination/source operands, legal element widths, and restricted predicates `p0..p7`. Dependencies: `llvm-mc` error emission matched with `FileCheck`. Integration role: pins operand-validation diagnostics separately from encoding tests. Risks/study notes: diagnostic wording is part of the contract here; small parser-message edits require synchronized updates.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmulx.s`
Purpose: positive encode/decode coverage for predicated `fmulx` on `.h/.s/.d`. Important configuration mirrors the standard SVE test harness and adds MOVPRFX compatibility cases. Integration role: verifies opcode bytes, instruction printing, feature gating, and unknown-disassembly behavior. Risks/study notes: narrower than `fmul.s`, focused on the tied predicated vector form only, so it complements the diagnostics file cleanly.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fneg-diagnostics.s`
Purpose: negative coverage for predicated `fneg`. Important symbols: invalid predicate `p8/m` and invalid element-width combinations (`.b`, mixed `.h`/`.s`). Integration role: ensures the assembler rejects unsupported widths and predicate registers before encoding. Risks/study notes: this is a simple validator test, so any widening/narrowing of accepted forms will show up immediately here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fneg.s`
Purpose: positive tests for predicated unary `fneg` across `.h/.s/.d`, including MOVPRFX compatibility. Important checks lock down encodings and disassembly text under SVE/SME and unknown output without SVE. Integration role: guards unary FP negate opcode selection and prefix legality. Risks/study notes: because the operation is unary, tied-operand logic is absent; failures here usually point to opcode-table or MOVPRFX handling changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmad-diagnostics.s`
Purpose: negative validation for predicated fused negative multiply-add `fnmad`. Important cases: invalid restricted predicate, invalid widths (`.b`, mismatched `.s` vs `.h`), and rejection of indexed-lane syntax. Integration role: confirms parser shape for four-operand predicated FMA-family instructions. Risks/study notes: the “element index is not allowed” case distinguishes this instruction from lane forms like `fmul`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmad.s`
Purpose: positive encode/decode checks for `fnmad` on `.h/.s/.d`, plus MOVPRFX compatibility. Important configuration is the standard SVE/SME/unknown matrix. Integration role: covers one member of the FMA-family opcode cluster where sign/operation bits are easy to regress. Risks/study notes: neighboring `fnmla/fnmls/fnmsb` files differ mainly in encoding bits, so cross-file comparison is useful when debugging tablegen changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmla-diagnostics.s`
Purpose: negative parser coverage for `fnmla`. Important checks: invalid predicate, invalid width mismatch, and illegal element-index syntax. Integration role: keeps `fnmla` operand rules aligned with the other predicated FMA-family instructions. Risks/study notes: mostly a parallel test to `fnmad-diagnostics.s`; inconsistency across these files usually signals parser-rule drift.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmla.s`
Purpose: positive coverage for `fnmla` encoding/printing and MOVPRFX interaction. Important symbols: `.h/.s/.d` predicated forms, feature-gating checks, and unknown decode expectations. Integration role: regression guard for one FMA-family opcode variant. Risks/study notes: compare only the opcode bytes against `fnmad/fnmls/fnmsb`; operand structure is otherwise identical.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmls-diagnostics.s`
Purpose: negative validation for `fnmls`. Important checks mirror the FMA-family pattern: restricted predicate, width mismatch, and invalid indexed operand. Integration role: ensures consistent diagnostics for another sign/operation combination in the fused FP group. Risks/study notes: high duplication means broad parser refactors can require synchronized edits across several sibling files.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmls.s`
Purpose: positive encode/decode tests for `fnmls` across `.h/.s/.d`, including MOVPRFX compatibility. Dependencies: `llvm-mc`, `llvm-objdump`, `FileCheck`. Integration role: locks down opcode selection and printer output for this fused negated multiply-subtract form. Risks/study notes: useful as a byte-level comparator against `fnmla.s` and `fnmsb.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmsb-diagnostics.s`
Purpose: negative parser coverage for `fnmsb`. Important checks: restricted predicate range, invalid widths, and rejection of element-indexed operand syntax. Integration role: closes out the diagnostic matrix for the FMA-family negative/sign variants. Risks/study notes: because these files are nearly isomorphic, accidental copy/paste errors in diagnostics are a maintenance risk.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmsb.s`
Purpose: positive coverage for `fnmsb` encoding, printing, feature gating, and MOVPRFX compatibility. Important symbols: `.h/.s/.d` predicated forms. Integration role: validates the final fused FP negative-opcode sibling in this subset. Risks/study notes: byte differences versus `fnmad/fnmla/fnmls` are small, so this file is sensitive to encoding-bit regressions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frecpe-diagnostics.s`
Purpose: negative tests for reciprocal-estimate `frecpe`. Important checks reject `.b` width and mark MOVPRFX-following use as unpredictable, suggesting plain `mov`. Integration role: captures both operand validation and special prefix incompatibility diagnostics for a non-predicated FP estimate instruction. Risks/study notes: MOVPRFX restrictions here differ from many predicated arithmetic ops that allow the prefix.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frecpe.s`
Purpose: positive encode/decode coverage for `frecpe` on `.h/.s/.d`. Important configuration: standard SVE/SME/unknown harness, but no MOVPRFX compatibility section because the instruction is intentionally incompatible. Integration role: pins opcode bytes and feature requirements for reciprocal-estimate unary forms. Risks/study notes: pair this with the diagnostics file to understand the explicit MOVPRFX ban.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frecps-diagnostics.s`
Purpose: negative validation for `frecps` reciprocal-step forms. Important checks reject `.b` or mismatched widths and forbid execution after MOVPRFX. Integration role: verifies parser constraints for the non-predicated binary estimate-step instruction. Risks/study notes: MOVPRFX unpredictability is the main nontrivial rule here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frecps.s`
Purpose: positive encode/decode tests for `frecps` on `.h/.s/.d`. Important symbols: three binary vector forms and standard feature/unknown-disassembly checks. Integration role: regression guard for reciprocal-step opcode selection and printing. Risks/study notes: absence of MOVPRFX-positive cases is intentional and should not be “filled in.”

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frecpx-diagnostics.s`
Purpose: negative coverage for predicated `frecpx`. Important checks reject `.b`, reject `/z` form as requiring newer `sme2p2 or sve2p2`, and reject predicate `p8`. Integration role: validates both operand shape and architecture-version gating diagnostics. Risks/study notes: the `/m` vs `/z` distinction is semantically important and easy to miss.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frecpx.s`
Purpose: positive encode/decode tests for predicated `frecpx` across `.h/.s/.d` plus legal MOVPRFX pairings. Important configuration still uses `+sve`/`+sme`, so the accepted forms here are the older `/m` variants. Integration role: guards opcode bytes, predicated unary printing, and MOVPRFX legality. Risks/study notes: compare with diagnostics to understand that only certain predicate decorators are accepted.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frinta-diagnostics.s`
Purpose: negative parser checks for predicated `frinta`. Important checks: `.b` invalid, `/z` variant gated behind `sme2p2 or sve2p2`, and predicate limited to `p0..p7`. Integration role: protects newer-ISA gating and predicate validation for rounding instructions. Risks/study notes: the same pattern repeats across the `frint*` family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frinta.s`
Purpose: positive coverage for predicated `frinta` on `.h/.s/.d`, including MOVPRFX compatibility. Important symbols: standard RUN matrix and exact bytes per width. Integration role: one member of the rounding-op family, useful for verifying shared decode/printer behavior with variant-specific opcode bits. Risks/study notes: compare against `frinti/m/n/p/x/z` to isolate opcode-field differences.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frinti-diagnostics.s`
Purpose: negative validation for `frinti`. Important checks mirror `frinta-diagnostics.s`: invalid `.b`, `/z` requiring newer ISA, invalid restricted predicate. Integration role: keeps the assembler’s acceptance matrix aligned across rounding variants. Risks/study notes: diagnostic duplication is deliberate; divergence would be suspicious.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frinti.s`
Purpose: positive encode/decode and MOVPRFX tests for `frinti`. Important symbols: `.h/.s/.d` predicated forms with exact opcode bytes. Integration role: regression guard for round-to-integer variant selection. Risks/study notes: printer text is nearly identical across files, so byte checks carry most of the discriminating value.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frintm-diagnostics.s`
Purpose: negative coverage for `frintm`. Important checks enforce width, restricted predicate, and newer-ISA gating of `/z`. Integration role: parser-level guard for round-toward-minus-infinity predicated forms. Risks/study notes: same structure as the other `frint*` diagnostics files.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frintm.s`
Purpose: positive encode/decode coverage for predicated `frintm` with MOVPRFX compatibility. Important configuration: standard SVE/SME/unknown toolchain checks. Integration role: preserves opcode and pretty-printer behavior for this rounding mode. Risks/study notes: byte deltas versus sibling `frint*` files are the key study point.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frintn-diagnostics.s`
Purpose: negative validation for `frintn`. Important checks are identical in structure to the rest of the family: invalid `.b`, `/z` ISA mismatch, invalid predicate `p8`. Integration role: keeps rounding-family diagnostics uniform. Risks/study notes: useful mostly as coverage redundancy over shared parser rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frintn.s`
Purpose: positive tests for predicated `frintn` on `.h/.s/.d`, plus MOVPRFX compatibility. Important symbols: feature gating via `sve or sme` and exact encoding bytes. Integration role: locks down round-to-nearest behavior in the MC layer. Risks/study notes: because syntax is uniform, this file mostly detects opcode-table regressions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frintp-diagnostics.s`
Purpose: negative parser checks for `frintp`. Important constraints: invalid `.b`, `/z` gated to `sme2p2 or sve2p2`, and restricted predicate range. Integration role: one more rounding-family validator. Risks/study notes: no unique parser rule beyond the shared family pattern.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frintp.s`
Purpose: positive coverage for predicated `frintp` with MOVPRFX legality. Important configuration mirrors the common SVE test harness. Integration role: regression guard for round-toward-plus-infinity encoding and printing. Risks/study notes: use with adjacent `frint*` files to decode the opcode-field pattern.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frintx-diagnostics.s`
Purpose: negative validation for `frintx`. Important checks: invalid `.b`, forbidden `/z` without newer ISA, invalid `p8`. Integration role: keeps parser constraints consistent across the rounding family. Risks/study notes: diagnostic text stability matters because checks match exact wording.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frintx.s`
Purpose: positive encode/decode/MOVPRFX coverage for `frintx`. Important symbols: three widths, standard SVE/SME/unknown checks. Integration role: preserves MC behavior for round-to-integral-exact-style variant. Risks/study notes: differences from `frinti`/`frintz` live only in opcode bytes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frintz-diagnostics.s`
Purpose: negative parser coverage for `frintz`. Important checks match the established rounding-family pattern: invalid width, invalid restricted predicate, newer-ISA-only `/z`. Integration role: completes the validator set for round-toward-zero. Risks/study notes: minimal standalone logic; mostly regression protection against shared parser changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frintz.s`
Purpose: positive tests for predicated `frintz` encodings and MOVPRFX interaction. Important configuration: same multi-tool RUN harness as sibling files. Integration role: opcode/printer regression coverage for the final rounding mode in this cluster. Risks/study notes: compare bytes across `frint*` files rather than syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frsqrte-diagnostics.s`
Purpose: negative tests for reciprocal-square-root estimate `frsqrte`. Important checks reject `.b` and flag MOVPRFX-following use as unpredictable. Integration role: validates non-predicated unary estimate rules and prefix restrictions. Risks/study notes: same MOVPRFX incompatibility pattern as `frecpe`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frsqrte.s`
Purpose: positive encode/decode coverage for `frsqrte` on `.h/.s/.d`. Important symbols: exact encodings and shared SVE/SME/unknown harness. Integration role: regression guard for estimate opcode selection and printing. Risks/study notes: no MOVPRFX-positive cases by design.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frsqrts-diagnostics.s`
Purpose: negative validation for reciprocal-square-root step `frsqrts`. Important checks reject `.b`/mismatched widths and MOVPRFX-following use. Integration role: parser and semantic guard for the binary estimate-step instruction. Risks/study notes: paired with the positive file, this documents that only plain vector syntax is accepted.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frsqrts.s`
Purpose: positive encode/decode tests for `frsqrts` across `.h/.s/.d`. Important configuration: shared harness; no MOVPRFX compatibility because the diagnostic file marks it unpredictable. Integration role: preserves opcode bytes and printer output. Risks/study notes: another estimate-step counterpart to `frecps`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fscale-diagnostics.s`
Purpose: negative coverage for predicated `fscale`. Important checks: destination/source tie requirement, invalid widths, and restricted predicate `p0..p7`. Integration role: validates operand semantics for a predicated FP scaling instruction whose first source is tied to destination. Risks/study notes: tied-operand diagnostics are the distinctive rule here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fscale.s`
Purpose: positive encode/decode and MOVPRFX tests for predicated `fscale`. Important symbols: `.h/.s/.d` tied forms with exact bytes and feature gating. Integration role: regression coverage for tied predicated arithmetic encodings. Risks/study notes: if dest/source tie rules change, both this file and its diagnostics sibling need attention.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fsqrt-diagnostics.s`
Purpose: negative parser checks for predicated `fsqrt`. Important checks reject `.b`, reject `/z` without newer ISA, and enforce restricted predicates. Integration role: unary FP sqrt validator. Risks/study notes: same structure as the `frint*` diagnostics, so shared parser changes can fan out here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fsqrt.s`
Purpose: positive coverage for predicated `fsqrt` across `.h/.s/.d`, with MOVPRFX compatibility. Important configuration follows the common SVE harness. Integration role: guards opcode bytes, printer normalization, and MOVPRFX legality for predicated square root. Risks/study notes: useful reference for other predicated unary FP instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fsub-diagnostics.s`
Purpose: broad negative coverage for `fsub` across immediate, predicated vector, and unpredicated vector forms. Important checks: only immediates `0.5`/`1.0` are accepted, dest/source tie rules apply to predicated vector form, widths must match, predicates are restricted, and non-predicated vector `fsub` is MOVPRFX-incompatible. Integration role: documents most parser rules for this multi-form instruction family. Risks/study notes: this file is dense and sensitive to assembler normalization and MOVPRFX semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fsub.s`
Purpose: positive encode/decode coverage for `fsub` immediate, predicated vector, and unpredicated vector forms, including legal MOVPRFX pairings for predicated variants. Important symbols: immediate normalization (`0.500...` -> `0.5`, `1.000...` -> `1.0`), feature gating, unknown-disassembly checks. Integration role: major regression suite for FP subtract syntax diversity. Risks/study notes: the file mixes forms with different MOVPRFX legality rules; that separation matters when debugging failures.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fsubr-diagnostics.s`
Purpose: negative validation for reverse subtract `fsubr`. Important checks mirror `fsub`: immediate domain restricted to `0.5`/`1.0`, tied operands in predicated vector form, width/predicate constraints. Integration role: ensures reversed-operand arithmetic uses the same parser constraints as plain `fsub`. Risks/study notes: compare against `fsub-diagnostics.s` for parity; differences should mainly be mnemonic-specific.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fsubr.s`
Purpose: positive encode/decode tests for `fsubr` immediate and vector forms, with MOVPRFX compatibility on predicated cases. Important configuration and check structure mirror `fsub.s`. Integration role: guards reversed-subtract opcode bytes and printer output. Risks/study notes: again, immediate normalization and MOVPRFX distinctions are the main semantics to preserve.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ftmad-diagnostics.s`
Purpose: negative coverage for `ftmad`, a tied three-vector-plus-immediate instruction. Important checks: invalid widths, destination/source tie requirement, immediate range `[0,7]`, and predicated MOVPRFX incompatibility warning that suggests unpredicated `movprfx`. Integration role: validates a more specialized FP instruction with unusual immediate and prefix rules. Risks/study notes: this file is one of the few to distinguish predicated vs unpredicated MOVPRFX in the diagnostic text.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ftmad.s`
Purpose: positive encode/decode tests for `ftmad` on `.h/.s/.d` and legal unpredicated MOVPRFX compatibility. Important configuration differs slightly: instruction requires `sve` only, not `sme`, and objdump uses `--no-print-imm-hex`. Integration role: guards a SVE-only instruction with tied operands and small immediate encoding. Risks/study notes: the absence of `+sme` acceptance is a key architectural distinction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ftsmul-diagnostics.s`
Purpose: negative validation for `ftsmul`. Important checks reject bad widths and forbid MOVPRFX-following use. Integration role: parser/semantic guard for another SVE-only FP helper instruction. Risks/study notes: simpler than `ftmad`; most value is in the MOVPRFX incompatibility contract.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ftsmul.s`
Purpose: positive encode/decode tests for `ftsmul` on `.h/.s/.d`. Important configuration marks the instruction as `sve`-only by expecting errors for both no-feature and `+sme`. Integration role: ensures streaming SME does not accidentally accept an SVE-only instruction. Risks/study notes: the SVE-vs-SME distinction is the main study point.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ftssel-diagnostics.s`
Purpose: negative parser checks for `ftssel`. Important checks reject `.b` and MOVPRFX-following use as unpredictable. Integration role: documents constraints for this SVE-only FP select-like instruction. Risks/study notes: diagnostic coverage is intentionally light because the syntax surface is small.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ftssel.s`
Purpose: positive encode/decode tests for `ftssel` on `.h/.s/.d`. Important configuration again treats it as `sve`-only, not accepted with `+sme`. Integration role: opcode/printer regression guard for this specialized FP instruction. Risks/study notes: unlike many neighboring files, encodings live under `0x04...` rather than `0x65...`, so this is a useful decode-table boundary marker.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/incb-diagnostics.s`
Purpose: negative parser coverage for scalar `incb`. Important checks reject wrong result register classes (`w0`, `sp`, vector form), invalid `mul` immediates `[1,16]`, and invalid predicate patterns/aliases. Integration role: validates the scalar “increment by vector-length bytes” pseudo/pattern syntax. Risks/study notes: this file shows how predicate-pattern operands can be numeric aliases as well as names like `pow2`/`vlN`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/incb.s`
Purpose: positive coverage for scalar `incb` aliases and predicate-pattern encodings. Important symbols: default alias collapsing (`incb x0, all` prints as `incb x0`), many `vlN`/numeric pattern encodings, and `mul #16`. Integration role: locks down the pattern-operand encoding map for the byte variant. Risks/study notes: because aliases normalize heavily, printer changes can break many checks even without encoding changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/incd-diagnostics.s`
Purpose: negative coverage for `incd` scalar and vector forms. Important checks reject wrong register classes, wrong vector element width unless `z?.d`, invalid `mul` immediates, invalid predicate patterns, and predicated MOVPRFX before vector form. Integration role: validates both scalar and vector-length increment semantics for doubleword elements. Risks/study notes: this file is richer than `incb-diagnostics.s` because `incd` has vector forms and MOVPRFX rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/incd.s`
Purpose: positive encode/decode coverage for vector and scalar `incd`, pattern aliases, and legal unpredicated MOVPRFX with vector forms. Important symbols: separate sections for vector aliases, scalar aliases, pattern encodings, and MOVPRFX compatibility. Integration role: strong regression coverage for operand overloading between scalar and vector forms. Risks/study notes: alias normalization hides some explicit operands (`all`, `mul #1`) in the printed form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/inch-diagnostics.s`
Purpose: negative validation for `inch` scalar/vector forms. Important checks enforce vector width `.h`, reject scalar wrong registers, validate `mul` range and predicate-pattern syntax, and forbid predicated MOVPRFX before vector forms. Integration role: mirrors `incd` behavior for halfword elements. Risks/study notes: cross-comparing `inch/incw/incd` clarifies element-width-specific opcode and validation differences.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/inch.s`
Purpose: positive tests for vector/scalar `inch`, alias normalization, predicate-pattern encodings, and legal unpredicated MOVPRFX. Important configuration is the standard SVE/SME matrix with `--no-print-imm-hex` for objdump. Integration role: preserves opcode mapping for the halfword increment family. Risks/study notes: one of several highly repetitive files; consistency matters more than unique logic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/incp-diagnostics.s`
Purpose: negative coverage for `incp`, which increments by active predicate count. Important checks reject invalid destination classes (`sp`, wrong vector width) and malformed predicate operands (`p0`, decorated scalar predicates, wrong element suffixes), plus predicated MOVPRFX incompatibility. Integration role: validates the distinctive predicate-operand syntax of `incp`. Risks/study notes: unlike `inc*` pattern forms, this instruction consumes an actual typed predicate register (`p?.b/.h/.s/.d`).

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/incp.s`
Purpose: positive encode/decode coverage for scalar and vector `incp` across predicate element sizes. Important symbols: `x0`/`xzr` scalar results, `z31.h/.s/.d` vector results, element-type inference when omitted, and legal unpredicated MOVPRFX. Integration role: guards parser/printer behavior for the predicate-popcount increment instruction. Risks/study notes: omitted predicate suffix printing is normalized to an explicit element suffix in output.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/incw-diagnostics.s`
Purpose: negative validation for `incw` scalar/vector forms. Important checks enforce `.s` vector width, legal scalar result registers, `mul` immediate range, predicate-pattern syntax, and no predicated MOVPRFX before vector forms. Integration role: word-element sibling of `inch`/`incd`. Risks/study notes: largely structural duplication, but still valuable for width-specific validation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/incw.s`
Purpose: positive tests for vector/scalar `incw`, alias normalization, predicate-pattern encodings, and legal unpredicated MOVPRFX. Important symbols: separated sections for vector aliases, scalar aliases, pattern tests, and MOVPRFX compatibility. Integration role: regression coverage for the word-element increment family. Risks/study notes: printed aliases collapse several syntactic spellings to the same canonical form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/index-diagnostics.s`
Purpose: negative coverage for `index` immediate/scalar combinations. Important checks enforce immediate range `[-16,15]`, reject invalid scalar register width combinations (`x` vs `w` depending on vector width), and mark both predicated/unpredicated MOVPRFX followed by `index` as unpredictable. Integration role: validates the many operand-form permutations of sequence generation. Risks/study notes: error text for invalid register combinations reuses the immediate-range wording, which is worth noting when reading failures.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/index.s`
Purpose: positive encode/decode coverage for all four `index` addressing/source combinations: immediate/immediate, immediate/scalar, scalar/immediate, scalar/scalar, over `.b/.h/.s/.d`. Important symbols: signed immediates, `wzr`/`xzr`, width-specific scalar classes, and full toolchain harness. Integration role: broad regression suite for a highly overloaded vector-sequence constructor. Risks/study notes: this file is the authoritative map of which scalar class pairs with each element width.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/insr-diagnostics.s`
Purpose: negative validation for `insr`, which inserts a scalar into a vector lane and shifts. Important checks reject mismatched scalar register classes (`w/x` and SIMD scalar `b/h/s/d` must match vector element width), and forbid predicated MOVPRFX beforehand. Integration role: captures the operand-typing matrix for a mixed vector-scalar instruction. Risks/study notes: the file shows both GPR and SIMD-scalar forms are accepted, but only with matching width.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/insr.s`
Purpose: positive encode/decode coverage for `insr` with both GPR and SIMD scalar sources across `.b/.h/.s/.d`, plus legal unpredicated MOVPRFX. Important symbols: `w0/x0`, `wzr/xzr`, `b31/h31/s31/d31`, and exact opcode differences between GPR vs FP/SIMD source classes. Integration role: regression guard for mixed-source operand decoding and printing. Risks/study notes: easy place for parser ambiguity bugs because two source-register namespaces are accepted.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lasta-diagnostics.s`
Purpose: negative coverage for `lasta`, which extracts the last active element under a predicate. Important checks enforce restricted predicate `p0..p7`, scalar/vector destination element-width compatibility, and MOVPRFX incompatibility. Integration role: validates one of the predicate-driven horizontal-extract instructions. Risks/study notes: this file documents both GPR and SIMD-scalar destination forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lasta.s`
Purpose: positive encode/decode tests for `lasta` into `w/x` and `b/h/s/d` destinations. Important symbols: separate encodings for GPR vs SIMD-scalar destinations and standard feature gating. Integration role: preserves assembler/disassembler behavior for last-active extraction. Risks/study notes: useful contrast with `lastb.s`, where only the chosen active element changes, not the general operand structure.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lastb-diagnostics.s`
Purpose: negative validation for `lastb`, paralleling `lasta`. Important checks: restricted predicates, destination/result width compatibility, and MOVPRFX incompatibility. Integration role: validates the “last before/last bottom” counterpart instruction under the same parser rules. Risks/study notes: almost identical to `lasta-diagnostics.s`; differences are mnemonic-only.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lastb.s`
Purpose: positive encode/decode coverage for `lastb` into GPR and SIMD-scalar destinations. Important symbols: `.b/.h/.s/.d` vector source widths and exact encoding bytes distinct from `lasta`. Integration role: regression guard for the second active-element extraction opcode. Risks/study notes: this is best read alongside `lasta.s` to isolate opcode-bit changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1b-diagnostics.s`
Purpose: extensive negative coverage for `ld1b` gather/load variants. Important checks enforce `mul vl` index range `[-8,7]`, restricted predicates, valid single-register vector lists, scalar+scalar address syntax (`x0..x30` without shift), scalar+vector address syntax and required extend kinds, vector+immediate range `[0,31]`, and MOVPRFX incompatibility. Integration role: documents the full parser surface for byte loads with widening/gather addressing forms. Risks/study notes: this is one of the densest parser files in the subset and a key reference for SVE memory addressing diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1b-sve-only.s`
Purpose: positive tests for `ld1b` forms legal only in SVE, not streaming SME. Important symbols: scalar+vector gather with `uxtw/sxtw`, vector-base forms `[z?.s/#imm]` and `[z?.d/#imm]`, and explicit expectation that `+sme` still errors. Integration role: distinguishes plain SVE gather/load forms from the shared SVE-or-SME subset. Risks/study notes: these tests are architectural-mode guards more than parser-shape tests.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1b.s`
Purpose: positive encode/decode coverage for common `ld1b` contiguous and scalar-indexed forms, including canonicalization from `z0.b` to `{ z0.b }`. Important symbols: widening destination widths `.b/.h/.s/.d`, `mul vl` addressing, scalar+scalar addressing, and standard SVE/SME/unknown checks. Integration role: main regression suite for byte loads available in both SVE and SME streaming mode. Risks/study notes: syntax canonicalization is prominent here, so printer changes can be noisy.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1d-diagnostics.s`
Purpose: negative coverage for `ld1d`. Important checks enforce `mul vl` index range, restricted predicates, valid vector list shape, scalar+scalar addresses requiring `lsl #3`, scalar+vector addressing with exact `lsl/uxtw/sxtw #3` rules, vector-base immediate multiples of 8 in `[0,248]`, and MOVPRFX incompatibility. Integration role: parser reference for 64-bit element loads and their gather forms. Risks/study notes: shift-specific diagnostic text is a useful clue when debugging address-mode parsing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1d-sve-only.s`
Purpose: positive coverage for SVE-only `ld1d` gather/vector-base forms excluded from SME streaming mode. Important symbols: scalar+vector addressing with `lsl/uxtw/sxtw #3` and vector-base `[z?.d,#imm]`. Integration role: architectural-mode boundary test similar to `ld1b-sve-only.s`, but specialized to 64-bit elements. Risks/study notes: these forms are accepted only with `+sve`, so mode-regression bugs surface here first.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1d.s`
Purpose: positive encode/decode coverage for common `ld1d` forms: contiguous load, `mul vl`, and scalar+scalar `lsl #3` addressing. Important symbols: canonical vector-list printing and shared SVE/SME acceptance. Integration role: baseline regression suite for 64-bit contiguous loads. Risks/study notes: gather/vector-base forms are intentionally split into the SVE-only file.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1h-diagnostics.s`
Purpose: negative parser coverage for `ld1h`. Important checks enforce `mul vl` range `[-8,7]`, restricted predicates, single-register vector lists, scalar+scalar addresses requiring `lsl #1`, scalar+vector addressing with precise extend/shift requirements, vector-base immediate multiples of 2 in `[0,62]`, and MOVPRFX incompatibility. Integration role: reference for halfword load parsing/widening rules. Risks/study notes: this file shows how address constraints scale with element size.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1h-sve-only.s`
Purpose: positive coverage for SVE-only `ld1h` gather/vector-base forms not legal in streaming SME. Important symbols: scalar+vector `uxtw/sxtw #1`, `z?.d` gather with `lsl/uxtw/sxtw #1`, and vector-base `[z?.s/#62]` or `[z?.d/#62]`. Integration role: guards architecture-mode restrictions on halfword gather forms. Risks/study notes: immediate maxima here encode element-size scaling and are easy to regress.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1h.s`
Purpose: positive encode/decode coverage for shared `ld1h` contiguous and scalar-indexed forms. Important symbols: widening destination widths `.h/.s/.d`, `mul vl` addressing, `lsl #1` scalar indexing, and canonical vector-list printing. Integration role: main regression file for halfword loads accepted in both SVE and SME. Risks/study notes: compare against `ld1b.s`/`ld1d.s` for the common canonicalization pattern and size-scaled addressing bits.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rb-diagnostics.s`
Purpose: negative coverage for `ld1rb`, the replicated byte scalar load. Important checks enforce immediate range `[0,63]`, restricted predicates, and MOVPRFX incompatibility. Integration role: validates the simpler scalar-address replicated-load syntax. Risks/study notes: unlike `ld1b`, there are no gather/vector-base forms here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rb.s`
Purpose: positive encode/decode tests for `ld1rb` replicating into `.b/.h/.s/.d` vectors from scalar memory with optional immediate byte offset. Important symbols: destination-width-specific encodings and max offset `#63`. Integration role: regression guard for replicated byte loads and their sign/zero-extension destination patterns. Risks/study notes: printer always canonicalizes to vector-list form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rd-diagnostics.s`
Purpose: negative validation for `ld1rd` replicated doubleword loads. Important checks enforce offset multiples of 8 in `[0,504]`, destination width `.d` only, restricted predicates, and MOVPRFX incompatibility. Integration role: parser/semantic guard for the 64-bit replicated scalar load. Risks/study notes: this file highlights that immediate range scales with loaded scalar size, not destination vector length.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rd.s`
Purpose: positive encode/decode coverage for `ld1rd` into `{ z?.d }` with no offset or max offset `#504`. Important symbols: shared SVE/SME acceptance and canonical vector-list printing. Integration role: preserves the simplest replicated 64-bit scalar load behavior. Risks/study notes: narrow file, mainly useful as an encoding anchor.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rh-diagnostics.s`
Purpose: negative coverage for `ld1rh` replicated halfword loads. Important checks: offset multiples of 2 in `[0,126]`, destination widths `.h/.s/.d` only, restricted predicates, and MOVPRFX incompatibility. Integration role: validator for replicated 16-bit scalar loads with widening destinations. Risks/study notes: compare with `ld1rb-diagnostics.s` and `ld1rd-diagnostics.s` to see how size drives offset rules and allowed result widths.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rh.s`
Purpose: positive encode/decode tests for `ld1rh` into `.h/.s/.d` vector elements with immediate offsets up to `#126`. Important symbols: width-dependent encodings and shared harness. Integration role: regression guard for replicated halfword scalar loads and widening behavior. Risks/study notes: printer canonicalization again uses `{ zN.T }` form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqb-diagnostics.s`
Purpose: negative coverage for `ld1rqb`, which replicates a 16-byte quadword-sized block into byte elements. Important checks enforce signed immediate multiples of 16 in `[-128,112]`, reject `MUL VL` suffix, require destination `.b`, enforce plain scalar+scalar addressing without shift, and flag MOVPRFX incompatibility. Integration role: validates one of the structure-replicating load forms with a distinct addressing model. Risks/study notes: immediate is raw bytes, not VL-scaled, which is easy to confuse with `ld1b`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqb.s`
Purpose: positive encode/decode tests for `ld1rqb` with base-only, base+register, and signed immediate offsets. Important symbols: canonical `{ z?.b }` printing and raw signed 16-byte-step offsets. Integration role: regression guard for replicated quad-byte block loads. Risks/study notes: this file’s addressing rules are simpler than gather loads but different from replicated scalar loads.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqd-diagnostics.s`
Purpose: negative coverage for `ld1rqd`, the quadword-replicating load targeting `.d` elements. Important checks enforce signed immediate multiples of 16 in `[-128,112]`, reject `MUL VL`, require destination `.d`, demand scalar+scalar addressing with `lsl #3`, and forbid MOVPRFX-following use. Integration role: validates the size-specific addressing/typing rules for this replicate form. Risks/study notes: note the contrast with `ld1rqb/rqh/rqw`, where the required register shift matches element size.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqd.s`
Purpose: positive encode/decode coverage for `ld1rqd` with base-only, base+register `lsl #3`, and signed 16-byte-step immediates. Important symbols: canonical vector-list printing and shared SVE/SME harness. Integration role: preserves the 64-bit-element replicate-quadword load behavior. Risks/study notes: the immediate is still stepped by 16 despite `.d` destination width.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqh-diagnostics.s`
Purpose: negative validation for `ld1rqh`. Important checks enforce signed immediate multiples of 16 in `[-128,112]`, reject `MUL VL`, require destination `.h`, demand scalar+scalar addressing with `lsl #1`, and flag MOVPRFX incompatibility. Integration role: parser guard for the halfword-element replicate-quadword load. Risks/study notes: again, the offset step is 16 bytes while register scaling follows destination element size.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqh.s`
Purpose: positive encode/decode tests for `ld1rqh` with base-only, base+register `lsl #1`, and signed 16-byte-step offsets. Important symbols: canonical `{ z?.h }` output and shared SVE/SME acceptance. Integration role: regression anchor for the halfword replicate-quadword form. Risks/study notes: comparing `ld1rqh.s` with `ld1rqd.s` exposes the destination-size-dependent register shift rule.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqw-diagnostics.s`
Purpose: negative coverage for `ld1rqw`. Important checks enforce signed immediate multiples of 16 in `[-128,112]`, reject `MUL VL`, require destination `.s`, require scalar+scalar `lsl #2`, and forbid MOVPRFX-following use. Integration role: validates the word-element replicate-quadword load syntax. Risks/study notes: together with `ld1rqb/rqh/rqd`, this completes the replicate-quadword family’s width matrix.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqw.s`
Purpose: positive encode/decode tests for `ld1rqw` using base-only, base+register `lsl #2`, and signed 16-byte-step immediates. Important symbols: canonical vector-list printing and shared harness. Integration role: regression guard for the `.s` member of the replicate-quadword load family. Risks/study notes: simple file, but it is the byte/halfword/word/doubleword family midpoint for debugging.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsb-diagnostics.s`
Purpose: negative validation for signed replicated byte loads `ld1rsb`. Important checks enforce immediate range `[0,63]`, destination widths excluding `.b`, restricted predicates, and MOVPRFX incompatibility. Integration role: documents scalar-byte-load sign-extension into `.h/.s/.d` vectors. Risks/study notes: the destination-width constraints distinguish this from zero-extending `ld1rb`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsb.s`
Purpose: positive encode/decode coverage for `ld1rsb` into `.h/.s/.d` vectors with optional immediate offsets. Important symbols: width-specific encodings showing sign-extension variant selection. Integration role: regression guard for signed replicated byte scalar loads. Risks/study notes: compare with `ld1rb.s` to see how signedness affects opcode fields and allowed widths.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsh-diagnostics.s`
Purpose: negative coverage for signed replicated halfword loads `ld1rsh`. Important checks enforce multiples-of-2 offsets in `[0,126]`, disallow `.b/.h` destinations, restrict predicates, and forbid MOVPRFX-following use. Integration role: validator for sign-extending 16-bit scalar loads into `.s/.d` vectors. Risks/study notes: offset and destination-width rules together distinguish it from both `ld1rh` and `ld1rsb`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsh.s`
Purpose: positive encode/decode tests for `ld1rsh` into `.s/.d` vectors with immediate offsets up to `#126`. Important symbols: canonical vector-list output and width-specific encodings. Integration role: regression guard for sign-extending halfword replicated loads. Risks/study notes: narrow file; most semantic complexity lives in the diagnostics sibling.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsw-diagnostics.s`
Purpose: negative validation for signed replicated word loads `ld1rsw`. Important checks enforce multiples-of-4 offsets in `[0,252]`, require destination `.d`, restricted predicates, and MOVPRFX incompatibility. Integration role: parser/semantic guard for sign-extending 32-bit scalar loads into 64-bit elements. Risks/study notes: this is the simplest signed-replicated family member because only `.d` is valid.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsw.s`
Purpose: positive encode/decode coverage for `ld1rsw` into `{ z?.d }` with immediate offsets up to `#252`. Important symbols: shared SVE/SME acceptance and canonical list printing. Integration role: regression guard for the signed replicated word-load opcode. Risks/study notes: primarily an encoding anchor.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rw-diagnostics.s`
Purpose: negative coverage for zero-extending replicated word loads `ld1rw`. Important checks enforce multiples-of-4 offsets in `[0,252]`, allow only `.s/.d` destinations, restrict predicates, and forbid MOVPRFX-following use. Integration role: validator for the unsigned 32-bit replicated load family. Risks/study notes: compare with `ld1rsw-diagnostics.s` to see the signed/unsigned destination-width differences.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rw.s`
Purpose: positive encode/decode tests for `ld1rw` into `.s/.d` vectors with immediate offsets. Important symbols: width-dependent encodings and canonical vector-list printing. Integration role: regression coverage for unsigned replicated word loads. Risks/study notes: paired naturally with `ld1rsw.s` for signedness comparison.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sb-diagnostics.s`
Purpose: extensive negative coverage for sign-extending `ld1sb` gather/load forms. Important checks reject `.b` destinations, enforce `mul vl` range `[-8,7]`, restricted predicates, single-register vector lists, scalar+scalar address syntax without shift, scalar+vector gather constraints (`uxtw/sxtw` only for `.s/.d` forms), vector-base immediate range `[0,31]`, and MOVPRFX incompatibility. Integration role: parser reference for sign-extending byte loads across widening/gather forms. Risks/study notes: structurally mirrors `ld1b-diagnostics.s`, but the destination-width rules and sign-extension semantics are the key differences.
