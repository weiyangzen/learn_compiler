## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4a-16to32.s`
Positive MC test for `umop4a` with `za?.s` destinations and `.h` sources under `-mattr=+sme-mop4`; `CHECK-INST/CHECK-ENCODING/CHECK-ERROR/CHECK-UNKNOWN` lock mnemonic text, exact bytes, feature gating, and fallback `<unknown>` disassembly. The operand sweep covers single-register and 2-register-list forms on both source operands, so it documents which encoding bits switch list-vs-single and high-register bank selection; risk is parser/disassembler drift around canonical list printing.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4a-64.s`
Positive encoding/round-trip coverage for `umop4a` into `za?.d`, requiring both `+sme-mop4` and `+sme-i16i64`. Important configuration is the dual feature gate and the same four-source-shape matrix as the 32-bit accumulate file; study note: this file isolates the `.d` form’s different opcode space while keeping operand-encoding patterns comparable.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4a-8to32.s`
Positive test for the byte-source `umop4a za?.s, ... .b` encodings under `+sme-mop4`, again checking assembly, disassembly, object round-trip, and unknown decoding without the feature. The chosen operands hit low/high ZA rows and both source-list combinations, making this a compact map of the byte-form opcode bits and a guard against canonical-print regressions.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4a-diagnostics.s`
Negative parser/validator coverage for `umop4a` with `+sme-mop4,+sme-i16i64`, pinning exact diagnostics for invalid ZA tiles, restricted first-source range `z0..z14`, restricted second-source range `z16..z30`, vector-list shape, and suffix mismatches. Integration-wise this constrains AArch64 operand-class checking and error wording; study notes are the explicit lane/range rules in comments and `CHECK` strings.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4s-16to32.s`
Positive MC test for `umop4s` halfword-to-`za?.s` forms under `+sme-mop4`; structurally it mirrors `umop4a-16to32.s` but with the signed variant’s opcode bits. The file’s value is comparative: only a few encoded bytes change, so failures localize mnemonic/opcode selection rather than operand packing.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4s-64.s`
Positive `.d` destination coverage for `umop4s`, gated by `+sme-mop4,+sme-i16i64`, with round-trip checks identical to the `umop4a` 64-bit test. It documents the 64-bit signed form’s opcode lane and preserves exact feature-error text for missing `sme-i16i64` or `sme-mop4`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4s-8to32.s`
Positive byte-source `umop4s` coverage for `za?.s` destinations under `+sme-mop4`, exercising the same source single/list permutations as the `umop4a` byte file. Study note: byte-form and halfword-form files together show the opcode nibble differences that come only from element width and mnemonic family.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4s-diagnostics.s`
Negative test for `umop4s` operand validation, matching the `umop4a` diagnostic structure: bad ZA rows, bad first/second source ranges, wrong list windows, and wrong type suffixes. This is important because it validates that the signed mnemonic reuses the same operand restrictions and emits stable parser errors.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/usmop4a-32.s`
Positive MC coverage for `usmop4a` into `za?.s` from byte sources under `+sme-mop4`; `RUN` lines verify assembly, object disassembly, missing-feature rejection, and re-encoding fidelity. The sample matrix spans all four source-shape combinations and both low/high register banks, so it doubles as compact documentation of operand packing for this mixed-sign family.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/usmop4a-64.s`
Positive `.d` form coverage for `usmop4a`, requiring `+sme-mop4,+sme-i16i64` and checking that the disassembler goes unknown when `sme-mop4` is removed. Important symbols are the `za?.d` forms and their exact encodings; risk is mis-gating or alias confusion between 32-bit and 64-bit opcode spaces.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/usmop4a-diagnostics.s`
Negative parser test for `usmop4a`, locking invalid ZA tile handling, first/second source register windows, vector-list validation, and suffix constraints for `.s` byte forms versus `.d` halfword forms. Study note: this file is effectively the operand contract for the mnemonic family.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/usmop4s-32.s`
Positive assembly/disassembly test for `usmop4s` byte-source forms under `+sme-mop4`, with exact `CHECK-ENCODING` bytes for low/high registers and list/non-list variants. Integration role is regression coverage for opcode selection and canonical pretty-printing.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/usmop4s-64.s`
Positive 64-bit destination coverage for `usmop4s`, explicitly depending on `+sme-mop4,+sme-i16i64` and validating unknown disassembly without `sme-mop4`. It isolates the `.d` opcode family while reusing the same operand topology as the 32-bit file.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/usmop4s-diagnostics.s`
Negative test for `usmop4s` validation rules: ZA tile ranges, first and second source restrictions, valid 2-register lists, and suffix legality. The main risk area it guards is accidental divergence between `usmop4a` and `usmop4s` operand checking.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/ustmopa-diagnostics.s`
Negative diagnostics for `ustmopa` under `+sme-tmop`, covering invalid ZA rows, malformed 2-register lists, restricted `z20..z23`/`z28..z31` lane-source registers, lane range `[0,3]`, and illegal suffixes. This file is useful study material because the `CHECK` strings spell out the tmop-specific register-class rules more clearly than the positive file.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/ustmopa.s`
Positive test for `ustmopa za?.s, {z?.b-z?.b}, z?.b, z?[lane]` with `+sme-tmop`, validating exact encodings, feature gating, objdump round-trip, and unknown decoding when the feature is removed. The chosen cases span low and extreme register numbers, so they expose ZA row, vector-list base, Zm, Zk, and lane-bit packing.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/utmopa-diagnostics.s`
Negative diagnostics for `utmopa` in both `.h` and `.b` source variants, checking invalid ZA rows, bad vector-list shape, invalid ZK register banks, lane bounds, suffix mismatches, and movprfx-unrelated operand legality. Integration role is parser/error-regression coverage for the non-`u s` tmop mnemonic family.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/utmopa.s`
Positive MC test for `utmopa` with halfword and byte forms under `+sme-tmop`; the two opcode groups are kept in one file to show their encoding relationship while reusing the same `RUN` harness. Study note: the encoded bytes differ mainly in the element-width/opcode field, while ZA/list/Zm/Zk/lane placement stays comparable.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p3/luti6-diagnostics.s`
Negative coverage for SME2.3 `luti6`, pinning several operand families: single-result byte form, 4-vector halfword results from paired tables plus lane, and 4-vector byte results from `zt0` plus a 3-register range. It also hardens movprfx hazard diagnostics, invalid `zt` selection, vector-count/stride checks, and lane bounds, so it documents the instruction’s complex operand grammar.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p3/luti6.s`
Positive encoding test for SME2.3 `luti6` under `+sme2p3`, covering single `z?.b` lookup, consecutive and strided 4-vector halfword destinations, and consecutive/strided 4-vector byte destinations fed by `zt0` or paired vector/lane sources. This is a dense reference file: it shows canonical syntax, exact encodings, feature gating, and the two distinct grouped addressing models used by `luti6`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/abs-diagnostics.s`
Negative parser test for predicated `abs`, verifying element-width agreement, mandatory `/m` predicate suffix, and restricted predicate range `p0..p7`. It is small but important because these are generic SVE unary-predicated validation rules reused by many instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/abs.s`
Positive encoding/disassembly coverage for predicated `abs` across `.b/.h/.s/.d`, enabled by either `+sve` or `+sme`. The movprfx pairs at the end verify legal compatibility and preserve exact encodings, so the file serves both as opcode coverage and a canonicalization check for unary predicated arithmetic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/add-diagnostics.s`
Broad negative coverage for SVE `add`: invalid registers/kinds, width mismatches, bad predicate suffixes, restricted predicate range, tied-destination requirements for predicated forms, immediate-range/shift rules, and movprfx unpredictability. Study note: the immediate diagnostics clearly define the accepted encoding space for scalar immediates by element width.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/add.s`
Positive test for nearly every `add` form visible here: vector-vector unpredicated, predicated tied-destination, and immediate forms for `.b/.h/.s/.d`, all accepted with `+sve` or `+sme`. Important details are alias/canonical-print behavior for shifted immediates, exact opcode differences by width, and legal movprfx sequences at the end.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/addpl-diagnostics.s`
Negative coverage for scalar `addpl`, checking the immediate index range `[-32,31]` and rejecting register operands in the immediate slot. This file mainly protects AArch64 parser immediate validation for predicate-length-scaled scalar addressing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/addpl.s`
Positive test for `addpl` on `x` registers and `sp`, showing boundary values `-32`, `-1`, `0`, and `31` under `+sve` or `+sme`. Integration role is straightforward opcode/pretty-print coverage for scalar pointer arithmetic by predicate lengths.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/addvl-diagnostics.s`
Negative parser test for `addvl`, identical in spirit to `addpl-diagnostics.s`: range `[-32,31]` and immediate-only operand class. It ensures the assembler does not accidentally accept general register third operands.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/addvl.s`
Positive encoding coverage for `addvl` with `x` and `sp`, using the same boundary immediates as `addpl.s`. Study note: pairing `addpl` and `addvl` makes the opcode distinction visible while keeping operand semantics parallel.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/adr-diagnostics.s`
Negative test for SVE `adr` vector addressing forms, exercising illegal element pairings, missing shift immediates, and invalid `lsl/uxtw/sxtw` combinations by width, plus movprfx unpredictability. The file effectively documents that `.s` accepts only `lsl`, while `.d` additionally accepts `uxtw/sxtw` with restricted shift amounts.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/adr.s`
Positive coverage for SVE `adr` with `.s` and `.d`, including defaulted shifts and explicit `lsl/uxtw/sxtw` variants. The exact encodings make this a useful mini-spec for how shift kind and amount occupy opcode bits in vector address generation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/and-diagnostics.s`
Negative test for `and` across logical-immediate, vector, predicated-vector, and predicate-result forms; it locks logical-immediate encodability, tied-destination rules, width agreement, predicate range, `.b`-only predicate-register forms, zeroing-only predicate behavior, and movprfx restrictions. This file is notable because it covers both vector and predicate namespaces in one mnemonic family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/and.s`
Positive encoding file for `and`, including logical immediates, vector-vector, predicated vector-vector, and predicate-result forms, plus alias canonicalization (`mov` for `and p?, p?/z, p?, same`). Risks guarded here are logical-immediate encode/decode symmetry, alias printing, and movprfx compatibility.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ands-diagnostics.s`
Negative test for `ands` predicate forms, ensuring predicate operands use `.b` and that only zeroing predication is accepted. It is a narrow validator regression file for flag-setting predicate logic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ands.s`
Positive encoding/alias coverage for `ands p?.b, p?/z, ...`, including canonical `movs` printing when source and second source match. Integration role is primarily opcode and alias regression coverage for predicate flag-setting logic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/andv-diagnostics.s`
Negative diagnostics for `andv`, covering destination element-width legality, invalid vector destinations, predicate-range enforcement, and movprfx hazards. Study note: this file clarifies that reduction result register width must match the vector element type exactly.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/andv.s`
Positive reduction test for `andv` across `.b/.h/.s/.d`, accepted with `+sve` or `+sme`. It is concise but important because reduction instructions cross vector and scalar register classes and often regress in printers or operand validation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/armv9.5a-cpa.s`
Positive feature-gating and encoding coverage for CPA-on-SVE instructions `addpt`, `subpt`, `madpt`, and `mlapt`, requiring both `+sve` and `+cpa`. The multi-prefix `RUN` matrix is the key configuration here: it distinguishes missing-SVE from missing-CPA errors and checks unknown disassembly when either feature is removed.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/asr-diagnostics.s`
Large negative test for `asr`, covering immediate ranges per element width, tied-destination rules for predicated forms, width matching for vector shift-source forms, predicate range, and movprfx unpredictability. It doubles as a compact specification of the legal immediate domain: `[1,8]`, `[1,16]`, `[1,32]`, `[1,64]`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/asr.s`
Positive coverage for three `asr` families: unpredicated immediate, predicated immediate, and register-controlled shifts using same-width or `.d` shift vectors. The file is valuable for study because the encoding series shows how element width and shift-source class alter opcode fields while syntax stays regular.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/asrd-diagnostics.s`
Negative test for `asrd`, focused on immediate-range validation for predicated forms across `.b/.h/.s/.d`. Integration role is narrower than `asr-diagnostics.s`, protecting the dedicated rounded/derived opcode family’s operand bounds.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/asrd.s`
Positive encoding test for predicated-immediate `asrd` across all widths, with movprfx compatibility cases appended. Important symbols are the width-specific opcodes and the exact max-immediate examples, which ensure boundary encodings are preserved.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/asrr-diagnostics.s`
Negative validator coverage for `asrr`, checking restricted predicate range and enforcing that the right-hand shift vector has legal element width for the chosen destination width. This file specifically guards the register-controlled predicated right-shift form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/asrr.s`
Positive test for `asrr` predicated register forms on `.b/.h/.s/.d`, plus legal movprfx pairings. It is the companion to `asrr-diagnostics.s`, ensuring the straightforward all-width encodings remain stable.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfcvt-diagnostics.s`
Negative BF16 test for `bfcvt`, verifying element-width legality, rejection of the `/z` form without newer `sve2p2/sme2p2`, restricted predicate range, and a movprfx hazard when element sizes differ. This documents that the visible file only accepts the predicated merging `z?.h <- z?.s` form in baseline SVE+BF16.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfcvt.s`
Positive encoding coverage for `bfcvt z?.h, p?/m, z?.s` with `+sve,+bf16` or `+sme,+bf16`, including legal movprfx sequences before the conversion. The repeated pattern around movprfx is the key integration note: the instruction is allowed after both predicated same-size and unpredicated prefixing in this tested form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfcvtnt-diagnostics.s`
Negative BF16 validator for `bfcvtnt`, checking width legality, rejection of `/z` without newer architecture levels, restricted predicate range, and movprfx unpredictability. Compared with `bfcvt-diagnostics.s`, it shows this variant is stricter about prefix interaction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfcvtnt.s`
Positive one-case encoding file for `bfcvtnt z?.h, p?/m, z?.s`; it exists mainly to pin the opcode and feature string for a small but distinct BF16 conversion mnemonic. Risk is low-volume coverage, but the exact encoding and gating are fixed.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfdot-diagnostics.s`
Negative BF16 test for `bfdot`, covering destination/source width legality, restricted `z0.h..z7.h` lane-source bank, indexed form lane bounds `[0,3]`, invalid indexed register classes, and predicated movprfx hazards. This file is important because indexed BF16 dot-product operands have unusual register-bank restrictions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfdot.s`
Positive BF16 coverage for `bfdot z?.s, z?.h, z?.h` and indexed `z?.h[lane]` forms with legal lanes `0` and `3`, plus legal unpredicated movprfx combinations. Study note: comparing plain and indexed encodings here reveals the lane field placement and restricted source-register class behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfmlal-diagnostics.s`
Negative BF16 test for `bfmlalb/bfmlalt`, pinning indexed lane range `[0,7]`, restricted indexed source bank `z0.h..z7.h`, valid vector kind suffixes, width matching, and predicated movprfx unpredictability. The caret-based `FileCheck` output makes this one especially useful for studying exact parser diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfmlal.s`
Positive BF16 coverage for `bfmlalb` and `bfmlalt` in vector and indexed-lane forms, including boundary lane `7` and several nontrivial register combinations. Integration role is broad opcode coverage plus confirmation that unpredicated `movprfx` can legally precede these accumulation forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfmmla-diagnostics.s`
Negative BF16 validator for `bfmmla`, focused on width mismatches and predicated movprfx hazards. It is intentionally compact because `bfmmla` has a simpler operand model than the lane-indexed BF16 multiply-accumulate tests.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfmmla.s`
Positive one-form encoding file for `bfmmla z?.s, z?.h, z?.h` with `+sve,+bf16`, plus a legal unpredicated movprfx sequence. The single opcode/feature assertion is the main integration value here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bic-diagnostics.s`
Negative test for `bic`, paralleling `and-diagnostics.s`: logical-immediate encodability, tied-destination requirements, width agreement, predicate range, `.b`-only predicate operands, zeroing-only predicate-result behavior, and movprfx restrictions. It ensures the complement-style aliases do not weaken validation compared with `and`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bic.s`
Positive encoding and alias coverage for `bic`, including logical-immediate cases that canonicalize to `and` with inverted masks, vector-vector and predicated forms, predicate-result forms, and alias printing for same-register widths. Study note: this file is a good reference for how assembler mnemonics and disassembler canonical mnemonics intentionally differ.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bics-diagnostics.s`
Negative validator for `bics` predicate forms, enforcing `.b`-typed predicate registers and rejecting merging predication. This is narrow but important because the flag-setting predicate variant has a smaller legal syntax space than plain `bic`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bics.s`
Positive encoding coverage for `bics p?.b, p?/z, ...`, using two representative cases. Its main role is fixing opcode bytes and confirming the mnemonic does not alias away like `ands`/`movs` did in the earlier family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brka-diagnostics.s`
Negative coverage for `brka`, proving only `.b` predicate types are accepted. This is a tiny file, but it isolates the predicate-type rule for the break-after family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brka.s`
Positive test for `brka` with both `/m` and `/z` predication, accepted with `+sve` or `+sme`. The two cases mostly document the single predication-bit difference in encoding.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkas-diagnostics.s`
Negative validator for flag-setting `brkas`, checking `.b`-only predicate typing and rejecting merging predication. This captures the syntax reduction relative to non-flag-setting `brka`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkas.s`
Positive one-case encoding file for `brkas` with zeroing predication. It primarily fixes the opcode and feature string for the flag-setting variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkb-diagnostics.s`
Negative test for `brkb`, again enforcing `.b` predicate types only. It mirrors `brka-diagnostics.s` for the before/b variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkb.s`
Positive encoding coverage for `brkb` with merging and zeroing predication. This file shows the opcode relationship between `brka` and `brkb` while reusing the same operand structure.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkbs-diagnostics.s`
Negative validator for `brkbs`, proving `.b`-only predicate typing and zeroing-only predication for the flag-setting form. Like the other `*s` files, it mainly protects syntax constraints.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkbs.s`
Positive one-case encoding test for `brkbs` using legal zeroing predication. The file’s value is straightforward opcode regression coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkn-diagnostics.s`
Negative coverage for `brkn`, verifying it only supports zeroing predication, has a tied destination/fourth operand, and only accepts `.b` predicates. The tied-operand check is the key semantic constraint preserved here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkn.s`
Positive test for `brkn p?.b, p?/z, p?.b, p?.b`, with a simple low-register and all-`p15` case. Integration role is opcode coverage plus confirmation of the tied-operand canonical form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkns-diagnostics.s`
Negative validator for flag-setting `brkns`, checking the same zeroing-only predication, tied-operand rule, and `.b`-only predicate typing as `brkn`. It ensures the `s` variant does not accidentally diverge in parser behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkns.s`
Positive one-case encoding coverage for `brkns`, with an additional all-`p15` case. The file mainly nails down opcode bytes for the flag-setting tied-operand form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkpa-diagnostics.s`
Negative test for `brkpa`, rejecting merging predication and non-`.b` predicate suffixes. This is the parser contract for the pairwise break-after predicate form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkpa.s`
Positive encoding coverage for `brkpa p?.b, p?/z, p?.b, p?.b`, using both mixed and all-`p15` operands. Study note: unlike `brkn`, no tied-operand restriction is enforced in the visible tests.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkpas-diagnostics.s`
Negative validator for `brkpas`, again proving zeroing-only predication and `.b`-only predicate types. Its role is small but necessary for the flag-setting pairwise variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkpas.s`
Positive one-case encoding file for `brkpas`, with a second all-`p15` case. It provides the opcode anchor for this flag-setting predicate instruction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkpb-diagnostics.s`
Negative test for `brkpb`, rejecting merging predication and non-`.b` predicate suffixes. This mirrors `brkpa-diagnostics.s` for the `b`/before variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkpb.s`
Positive coverage for `brkpb` with legal zeroing predication and mixed/all-`p15` predicate operands. The exact encodings distinguish it from `brkpa` while keeping syntax identical.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkpbs-diagnostics.s`
Negative validator for `brkpbs`, checking zeroing-only predication and `.b`-only predicate typing. This continues the consistent pattern across break-family `s` variants.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkpbs.s`
Positive one-case encoding file for `brkpbs`, with a second maximal-register example. It exists mainly to freeze opcode bytes and feature gating.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/clasta-diagnostics.s`
Large negative file for `clasta`, covering restricted predicate range, valid scalar/vector destination-width pairings, invalid cross-width combinations, and movprfx hazards for scalar, FP-scalar, and vector destinations. It is a good study reference because it reveals that the mnemonic spans integer scalar, FP scalar, and vector destinations but still requires element-width agreement with the source vector.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/clasta.s`
Positive encoding test for `clasta` across `w/x`, `b/h/s/d`, and `z` destinations, all using predicate `p7` and source `z31.*`. The file’s breadth makes it a compact opcode map for “last active” extraction across the three destination register classes, plus one legal movprfx vector case.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/clastb-diagnostics.s`
Negative coverage for `clastb`, structurally identical to `clasta-diagnostics.s`: bad predicates, bad width pairings across scalar/FP/vector destinations, and movprfx unpredictability. Its main role is ensuring the `b` variant inherits the same operand discipline.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/clastb.s`
Positive encoding file for `clastb` across scalar, FP-scalar, and vector destinations with matching element widths. Like `clasta.s`, it acts as an opcode reference and a regression test for the printer and matcher across multiple register classes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cls-diagnostics.s`
Negative test for predicated `cls`, checking predicate range and width agreement between destination and source vectors. It is a small generic unary-predicated validator file.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cls.s`
Positive encoding/disassembly test for predicated `cls` on `.b/.h/.s/.d`, with legal movprfx combinations. Integration role is standard SVE unary opcode coverage shared with `clz` and `abs`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/clz-diagnostics.s`
Negative validator for predicated `clz`, matching `cls-diagnostics.s`: restricted predicate range and width agreement. This isolates parser behavior for the count-leading-zeros unary operation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/clz.s`
Positive encoding test for predicated `clz` across all widths with movprfx compatibility cases. The file is mainly opcode coverage plus confirmation that unary predicated instructions stay legal after compatible prefixes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpeq-diagnostics.s`
Negative test for `cmpeq`, covering restricted predicate range, rejecting merging predication, width mismatches for both same-width and `.d`-rhs forms, immediate range `[-16,15]`, and movprfx unpredictability. Study note: the visible diagnostics define two legal source shapes for the positive file: same-width compare and compare against a `.d` source.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpeq.s`
Positive coverage for `cmpeq` with same-width vector operands, `.d` rhs-vector forms, and signed immediates `-16` and `15` across widths. The file is a compact reference for compare-result predicate syntax, exact encodings, and immediate-lane packing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpge-diagnostics.s`
Negative validator for `cmpge`, structurally parallel to `cmpeq-diagnostics.s`: restricted predicate range, zeroing-only predication, width constraints, immediate range `[-16,15]`, and movprfx hazards. This keeps compare-family operand rules aligned across different relational mnemonics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpge.s`
Positive encoding/disassembly test for `cmpge` with same-width vector forms, `.d` rhs-vector forms, and immediate boundary cases across `.b/.h/.s/.d`. Integration role is opcode coverage and printer stability for relational compare predicates.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpgt-diagnostics.s`
Negative coverage for `cmpgt`, again checking restricted predicate range, zeroing-only predication, width agreement, immediate range `[-16,15]`, and movprfx unpredictability. No positive file is visible in the prompt, so this section’s study value is mostly in the operand-contract and exact diagnostic text it preserves.
