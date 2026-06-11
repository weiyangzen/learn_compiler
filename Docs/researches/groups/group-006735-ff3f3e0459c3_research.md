## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1h-diagnostics.s`
Negative assembler test for `st1h` under `llvm-mc -triple=aarch64 -mattr=+sve`, using `FileCheck` to pin exact diagnostics and source echoing. It covers VL-scaled immediate bounds `[-8,7]`, restricted predicates `p0..p7` without suffixes, singleton vector-list syntax, scalar/scalar and scalar/vector addressing validation, vector-immediate index constraints (multiple of 2, `[0,62]`), and `movprfx` unpredictability checks; integration-wise this guards MC parser/semantic validation, with risk concentrated in brittle wording/line-number coupling.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1h-sve-only.s`
Positive/negative coverage for `st1h` forms that are valid only with `+sve`, not in streaming-only `+sme`; `RUN` lines check assembly, encoding bytes, objdump round-trip, missing-feature diagnostics, and `<unknown>` disassembly with `-mattr=-sve`. Important visible variants are scalar+vector address modes (`uxtw|sxtw`, optional `#1`, `lsl #1` for `.d`) and vector-base immediate forms, so this file’s integration role is feature gating and non-streaming legality rather than generic parsing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1h.s`
Main encode/decode regression for generic `st1h`, accepted with either `+sve` or `+sme`; dependencies are `llvm-mc`, `llvm-objdump`, and `FileCheck` prefixes for instruction text, encoding bytes, missing-feature errors, and unknown decode. It exercises alias normalization from bare `zN.{h,s,d}` to `{ zN.* }`, VL-scaled immediates, and register-offset forms requiring `lsl #1`; study note: compare against `st1h-sve-only.s` to separate universally legal forms from SVE-only non-streaming ones.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1w-diagnostics.s`
Negative test for `st1w` diagnostics under `+sve`, structurally mirroring `st1h-diagnostics.s` but with word-sized constraints. Key checks are VL offset range `[-8,7]`, predicate restrictions, singleton list validation, scalar offset requirement `lsl #2`, scalar/vector shift expectations (`#2`), vector-immediate multiple-of-4 range `[0,124]`, and `movprfx` hazards; risk is high duplication across width variants, but that duplication makes width-specific diagnostics explicit.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1w-sve-only.s`
SVE-only legality test for `st1w` forms excluded from streaming SME, with positive encode/disassemble checks and negative missing-feature assertions. Visible configuration anchors `.s` and `.d` scalar+vector address forms using `uxtw|sxtw`, optional `#2`, bare `.d`, and `lsl #2`, plus vector-base immediate forms; it integrates as a feature-gating regression for MC’s mode checks.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1w.s`
Positive regression for broadly legal `st1w` encodings under both `+sve` and `+sme`, including aliasing from `zN.{s,d}` to list form, VL-scaled immediates, and scalar register-offset mode with required `lsl #2`. Dependencies and role match the other `.s` files here: parser, encoder, objdump canonicalization, and disabled-SVE `<unknown>` fallback.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st2b-diagnostics.s`
Negative coverage for two-register byte stores `st2b`, validating immediate multiples-of-2 in `[-16,14]`, no-shift scalar offset rules, restricted predicates, exact two-register list shape, contiguous sequential registers, and `movprfx` incompatibility. The file’s main study value is showing how multi-vector store diagnostics add list-shape and stride rules on top of ordinary address/predicate validation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st2b.s`
Positive encode/decode test for `st2b` with register-offset and VL-scaled base forms, under both `+sve` and `+sme`. Important visible behavior is objdump canonicalizing `{ z0.b, z1.b }`, acceptance of plain base `[x0]` and register offset `[x0, x0]`, and exact bytes for immediate `mul vl` forms; this anchors MC encoding for paired byte stores.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st2d-diagnostics.s`
Negative regression for `st2d`, identical structure to `st2b-diagnostics.s` but with doubleword-specific `lsl #3` offset requirement. It covers multiples-of-2 VL offsets in `[-16,14]`, predicate/list validation, sequential-register enforcement, and `movprfx` hazards; study note: width changes only a few constraints, so this file is useful for spotting which diagnostics are element-size-derived.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st2d.s`
Positive `st2d` encoding/disassembly coverage for register-offset (`lsl #3`) and `mul vl` forms, accepted under `+sve` and `+sme`. It integrates as a width-specialized pair-store regression, with exact encoding bytes and unknown-disassembly fallback ensuring both assembler and disassembler tables stay aligned.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st2h-diagnostics.s`
Negative test for halfword pair stores `st2h`; key semantics are multiples-of-2 VL offsets in `[-16,14]`, required scalar offset shift `lsl #1`, predicate restriction to unsuffixed `p0..p7`, exact two-register list shape, sequential stride, and `movprfx` rejection. Risk is maintenance noise from repeated family patterns, but it gives width-localized failure messages.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st2h.s`
Positive coverage for `st2h` register-offset and VL-scaled immediate forms, with exact bytes and canonical disassembly. The file’s integration role is straightforward MC regression for paired halfword stores under both SVE and SME, with `-mattr=-sve` checks ensuring undecodable opcodes print as `<unknown>`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st2w-diagnostics.s`
Negative diagnostics for word pair stores `st2w`, checking multiples-of-2 VL offsets `[-16,14]`, `lsl #2` scalar offsets, restricted predicates, valid two-register lists, contiguous numbering, and `movprfx` hazards. This is the width-`w` counterpart of the other `st2*` negative files and documents which diagnostics are invariant versus size-derived.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st2w.s`
Positive encode/decode test for `st2w`, with register-offset `lsl #2`, plain base, and `mul vl` addressing. It anchors exact encodings and canonical range syntax `{ zN.s - zM.s }`, making it part of the MC encoder/disassembler regression net for structured word stores.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st3b-diagnostics.s`
Negative assembler test for triple-byte stores `st3b`, introducing multiples-of-3 VL offsets over `[-24,21]` and stricter three-register sequential-stride validation. It also checks no-shift scalar offset form, restricted predicates, malformed vector-list counts/classes, and `movprfx` unpredictability, so it is the first file here where list-contiguity rules become especially prominent.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st3b.s`
Positive regression for `st3b` encodings under `+sve/+sme`, covering register-offset, plain-base, and `mul vl` addressing. Important visible behavior is objdump collapsing contiguous triples to `{ zA.b - zC.b }`; this file integrates as the canonical encoder/disassembler check for structured three-byte stores.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st3d-diagnostics.s`
Negative test for triple doubleword stores `st3d`, combining multiples-of-3 VL offsets `[-24,21]`, required `lsl #3` scalar offsets, predicate restrictions, exact three-register contiguous lists, and `movprfx` hazards. Study note: comparing this with `st3b-diagnostics.s` isolates which rules come from vector-count versus element width.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st3d.s`
Positive encode/disassemble coverage for `st3d`, with bytes pinned for register-offset (`lsl #3`) and VL-immediate forms. It serves the same integration role as the other positive structured-store files, but for three-register `.d` stores and their canonical `{ zN.d - zM.d }` disassembly.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st3h-diagnostics.s`
Negative test for `st3h`, checking multiples-of-3 VL offsets `[-24,21]`, `lsl #1` scalar offsets, restricted predicates, exact three-register list shape, sequential stride, and `movprfx` rejection. This file is useful study material for how the assembler reports stride failures (`registers must have the same sequential stride`) on non-contiguous triplets.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st3h.s`
Positive regression for `st3h` encoding/disassembly, including standard contiguous triples and a wraparound list `{ z31.h, z0.h, z1.h }`. That wraparound case is the important extra symbol here: it proves MC accepts and encodes modulo-32 sequential lists, a detail with real decoder/pretty-printer risk.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st3w-diagnostics.s`
Negative diagnostics for `st3w`, covering multiples-of-3 VL offsets `[-24,21]`, `lsl #2` scalar offsets, restricted predicates, contiguous triple lists, malformed class/count cases, and `movprfx` unpredictability. Integration role is parser-semantic validation for structured word stores, with the same maintenance risk as sibling width variants.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st3w.s`
Positive `st3w` regression under SVE/SME, with bytes locked for register-offset and `mul vl` addressing and canonical triple-range formatting in objdump. It is a direct encoder/disassembler counterpart to `st3w-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st4b-diagnostics.s`
Negative coverage for four-register byte stores `st4b`, validating multiples-of-4 VL offsets in `[-32,28]`, no-shift scalar offset requirements, predicate restrictions, exact vector-count enforcement, sequential stride, and `movprfx` hazards. The new detail versus `st3*` is explicit “invalid number of vectors” coverage for overlong lists.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st4b.s`
Positive encode/decode file for `st4b`, checking register-offset, base-only, and `mul vl` forms plus canonical range printing `{ z0.b - z3.b }`. It anchors four-register list encoding and disassembly formatting for byte stores.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st4d-diagnostics.s`
Negative regression for `st4d`, with multiples-of-4 VL offsets `[-32,28]`, required `lsl #3`, predicate restrictions, vector-count validation, sequential stride, and `movprfx` rejection. Study note: this file combines both width-derived offset semantics and four-register list-shape rules, making it a compact summary of structured-store diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st4d.s`
Positive `st4d` encoding test for four `.d` registers, using exact bytes, canonical range syntax, and disabled-SVE unknown decoding. Its integration role is standard MC assembler/disassembler regression for the widest structured store variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st4h-diagnostics.s`
Negative test for `st4h`, covering multiples-of-4 VL offsets `[-32,28]`, `lsl #1` scalar offsets, restricted predicates, exact four-register list count, sequential stride, and `movprfx` incompatibility. The file explicitly documents class-mismatch and underfilled/overfilled list failures for halfword structured stores.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st4h.s`
Positive encode/disassemble regression for `st4h`, including a wraparound contiguous list `{ z29.h, z30.h, z31.h, z0.h }`. That wraparound case is the notable study point because it exercises modulo-32 sequential-list encoding for four-register groups, a common source of off-by-one decoder bugs.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st4w-diagnostics.s`
Negative diagnostics for `st4w`, mirroring other `st4*` files with multiples-of-4 VL offsets `[-32,28]`, `lsl #2` scalar offsets, predicate restrictions, exact four-register list requirements, stride checks, and `movprfx` rejection. Integration-wise it closes the width matrix for structured four-register store validation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st4w.s`
Positive `st4w` encoding/disassembly test with register-offset, base-only, and VL-immediate forms. It locks exact bytes and canonical four-register range formatting for word structured stores and participates in the standard unknown-decode fallback checks.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1b-diagnostics.s`
Negative test for non-temporal byte store `stnt1b`, covering VL offset range `[-8,7]`, source width restrictions to `.b`, unsuffixed restricted predicates, singleton vector-list syntax, and `movprfx` hazards. This file’s study value is that non-temporal stores look like regular stores but have stricter source-type rules and a distinct single-vector list spelling.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1b.s`
Positive encode/decode regression for `stnt1b`, checking aliasing between bare `z0.b` and `{ z0.b }`, VL-scaled immediates, and byte-sized register-offset `[x0, x0]` with no shift. It integrates as the non-temporal byte-store counterpart to the structured-store family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1d-diagnostics.s`
Negative assembler coverage for `stnt1d`, with VL offset bounds `[-8,7]`, source width restricted to `.d`, predicate validation, singleton vector-list syntax, and `movprfx` hazard checks on the `lsl #3` register-offset form. Risk is mostly exact-message brittleness, but the file clearly separates invalid element-width errors from generic operand rejection.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1d.s`
Positive encode/decode test for non-temporal doubleword store `stnt1d`, covering bare and braced spellings, VL-scaled offsets, and register-offset form requiring `lsl #3`. It anchors canonical disassembly and encoding bytes for this single-vector non-temporal store.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1h-diagnostics.s`
Negative regression for `stnt1h`, validating VL offset range `[-8,7]`, source width `.h` only, restricted predicates, singleton list syntax, and `movprfx` incompatibility on the `lsl #1` address form. Compared with `stnt1b/d/w`, this is the halfword-specific width gate.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1h.s`
Positive encode/decode file for `stnt1h`, checking aliasing between bare and list spellings, `mul vl` offsets, and register-offset `lsl #1`. Its integration role is straightforward MC coverage for non-temporal halfword store encoding and canonical printing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1w-diagnostics.s`
Negative diagnostics for `stnt1w`, covering VL bounds `[-8,7]`, source type `.s` only, predicate restrictions, singleton list syntax, and `movprfx` rejection on the `lsl #2` offset form. Study note: the repeated invalid `p0/z` and `p0/m` cases show this instruction expects a plain predicate register, not predication suffixes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1w.s`
Positive `stnt1w` encoding/disassembly coverage, with bare/list aliases, VL-scaled immediates, and register-offset `lsl #2`. It serves as the width-`w` non-temporal store regression and confirms disabled-SVE decode falls back to `<unknown>`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/str-diagnostics.s`
Negative test for SVE `str` of predicate and full `z` registers, pinning `mul vl` offset bounds `[-256,255]` and rejecting element-width suffixes like `z0.b`. Integration role is semantic validation for the generic scalable-register store, with the main study note being that full `z`/`p` registers are stored unsuffixed.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/str.s`
Positive regression for storing full scalable vector or predicate registers with `str`, including plain base and extreme `mul vl` offsets. Important visible symbols are `str zN` versus `str pN`, named encodings, and raw-system fallback `<unknown>` when SVE decoding is disabled; this anchors non-element-typed SVE memory ops.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sub-diagnostics.s`
Large negative coverage for SVE `sub`, spanning invalid register/class/width combinations, predication suffix rules (`/m` or `/z` only), restricted predicates, tied destination/source in predicated forms, immediate domains (`.b` only unshifted `[0,255]`; wider types allow `#imm` or `#imm, lsl #8` up to `65280`), and `movprfx` hazards. This file is a strong study reference for how LLVM’s MC layer splits vector-vector, predicated, and immediate forms into distinct validation paths.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sub.s`
Positive encode/decode regression for many `sub` forms: unpredicated vector-vector across all widths, predicated tied-destination forms, immediate forms with optional `lsl #8` on `h/s/d`, and legal `movprfx` pairings. The dense byte matrix and round-trip checks make this file central for MC encoder/disassembler stability, but it is also relatively brittle because any alias or pretty-print change touches many exact-byte assertions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/subr-diagnostics.s`
Negative test for `subr`, structurally parallel to `sub-diagnostics.s` but for reverse subtract. It validates element kinds/widths, predication syntax, restricted predicates, tied destination operand, immediate domains, and predicated-`movprfx` hazard behavior; study note: this file shows that reverse arithmetic shares nearly all parser rules with forward arithmetic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/subr.s`
Positive encode/decode matrix for `subr` predicated vector and immediate forms across supported widths, plus legal `movprfx` pairings. Its integration role is the reverse-subtract counterpart to `sub.s`, locking both encodings and canonical immediate pretty-printing (`#255, lsl #8` displayed as `#65280`).

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sunpkhi-diagnostics.s`
Negative test for `sunpkhi`, focused on invalid width ladders and `movprfx` incompatibility. The only legal visible ladder is source width widening by one step (`b->h`, `h->s`, `s->d`), so the file mainly guards operand typing and post-`movprfx` hazard checks.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sunpkhi.s`
Positive encode/decode regression for `sunpkhi` on all supported widenings: `z*.h <- z*.b`, `z*.s <- z*.h`, and `z*.d <- z*.s`. It integrates as a compact MC test for sign-unpack-high instructions, with low risk except for exact-byte churn if encoding tables move.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sunpklo-diagnostics.s`
Negative counterpart for `sunpklo`, again checking only invalid width ladders and `movprfx` hazards. Purpose and dependencies mirror `sunpkhi-diagnostics.s`; the study distinction is low-half rather than high-half unpack semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sunpklo.s`
Positive regression for `sunpklo` across the supported `b->h`, `h->s`, and `s->d` widening ladder, with exact encodings and unknown-decode checks. It complements `sunpkhi.s` and together these two files bracket unpack-low/high behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sxtb-diagnostics.s`
Negative test for predicated sign-extend-byte `sxtb`, checking matched element widths, required predicate suffixes, unsupported destination width `.b`, and restricted predicate `p0..p7`. This is a concise parser/semantic guard for a family where legality is determined almost entirely by width selection and predication syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sxtb.s`
Positive encode/decode coverage for `sxtb` at destination widths `.h/.s/.d`, predicated with `/m`, plus legal `movprfx` pairings. It anchors MC behavior for predicated sign extension and shows that the destination and source share the same nominal element suffix in assembly despite representing a widening semantic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sxth-diagnostics.s`
Negative regression for predicated sign-extend-halfword `sxth`, rejecting mismatched widths, missing predicate suffixes, unsupported `.b` and `.h` destinations, and invalid restricted predicates. Study note: the visible legality ladder is narrower than `sxtb`, only permitting `.s` and `.d`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sxth.s`
Positive test for `sxth` on `.s` and `.d` destinations with predicated `/m` form and legal `movprfx` composition. Integration role is the halfword sign-extension counterpart to `sxtb.s`, with exact encodings and canonical disassembly locked.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sxtw-diagnostics.s`
Negative test for predicated sign-extend-word `sxtw`, showing only `.d` is supported and that missing predicate suffixes or `p8` are rejected. This file is tiny but valuable because it nails the narrowest width ladder in the sign-extension family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sxtw.s`
Positive regression for `sxtw z*.d, p*/m, z*.d`, including legal `movprfx` pairings and exact encodings. It integrates as the minimal sign-extension-width case and is easy to maintain because the legal space is so small.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/system-regs-diagnostics.s`
Negative system-register test using both `+sve` and no-SVE configurations. It checks that `ID_AA64ZFR0_EL1` is read-only even with SVE enabled, and that `ID_AA64ZFR0_EL1`/`ZCR_EL{1,2,3,12}` are rejected as readable/writable system registers when `+sve` is absent; integration role is feature-gated system-register name validation rather than instruction encoding.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/system-regs.s`
Positive encode/disassemble regression for SVE system registers `ID_AA64ZFR0_EL1` and `ZCR_EL{1,2,3,12}` through `mrs`/`msr`, with no-SVE diagnostics and raw `S3_*` fallback disassembly under `-mattr=-sve`. This file ties named-register parsing to exact system instruction encodings and makes clear which names are just aliases over generic sysreg numbers.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/tbl-diagnostics.s`
Negative test for `tbl`, rejecting element-width mismatches and malformed table-list syntax, plus `movprfx` hazards. The visible semantics are simple: destination width must match table/index width, and the table operand uses a braced vector-list form even for a single register.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/tbl.s`
Positive encode/decode file for `tbl` across all widths, in both implicit single-table and explicit `{ zN.* }` spellings. Its integration role is to lock alias normalization and encoding equivalence between those spellings, with exact bytes and no-SVE fallback included.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/trn1-diagnostics.s`
Negative coverage for `trn1` on both data and predicate registers, checking bad vector kind qualifiers, width mismatches, missing operands, out-of-range register numbers/classes, and `movprfx` incompatibility for vector forms. This is a good study file for instructions that have parallel `z` and `p` register encodings but no predication operand.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/trn1.s`
Positive regression for `trn1` across all `z` widths and all predicate element widths (`p15.{b,h,s,d}`), with exact bytes and canonical disassembly. It integrates as a compact encoder/disassembler matrix for transpose/interleave-low behavior across both scalable data and predicate register classes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/trn2-diagnostics.s`
Negative counterpart to `trn1-diagnostics.s`, covering the same bad kinds, widths, operand counts, register-class mismatches, and `movprfx` hazards for `trn2`. The file mainly ensures the high-half transpose variant shares the same validation envelope.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/trn2.s`
Positive encode/decode regression for `trn2` over both `z` and `p` register classes and all supported widths. Role and dependencies match `trn1.s`; together they bracket the pair of transpose variants and make alias/byte drift easy to detect.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uabd-diagnostics.s`
Very small negative test for predicated `uabd`, checking only the restricted predicate rule (`p0..p7`, unsuffixed). Its narrow scope suggests other operand legality is already well covered elsewhere; this file exists to prevent accidental predicate-class regression.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uabd.s`
Positive regression for predicated unsigned absolute difference `uabd` across `.b/.h/.s/.d`, plus legal `movprfx` pairings. It anchors tied-destination predicated arithmetic encoding and the standard SVE/SME feature gating pattern.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uaddv-diagnostics.s`
Negative reduction test for `uaddv`, checking destination/source width pairing, scalar destination register class, restricted predicates, and `movprfx` hazards. Study note: the visible destination is a scalar SIMD register (`b/h/s/d` or `d` depending on width), not an SVE `z` register, which is why wrong scalar classes are caught here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uaddv.s`
Positive encode/decode coverage for unsigned horizontal add reduction `uaddv` from `z31.{b,h,s,d}` into scalar `d0`. Integration role is reduction-specific MC regression; the exact bytes and simple operand matrix make it easy to spot changes in reduction instruction tables.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ucvtf-diagnostics.s`
Negative test for predicated unsigned-int-to-float conversion `ucvtf`, primarily validating permitted width ladders and restricted predicates. It shows that not every source/destination pair is legal: some widening/narrowing combinations are explicitly rejected even though source and destination are both scalable registers.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ucvtf.s`
Positive matrix for `ucvtf`, covering visible legal ladders `h<-h/s/d`, `s<-s/d`, and `d<-s/d`, all predicated with `/m`, plus legal `movprfx` composition. This file integrates as a conversion-table regression and is especially useful for studying which integer-to-float width transforms LLVM exposes in assembly syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/udiv-diagnostics.s`
Negative test for predicated unsigned divide `udiv`, rejecting `.b/.h` widths, non-tied destination/source in predicated form, and invalid restricted predicates. It is a concise study note that SVE `udiv` only exists here for `.s` and `.d` and uses the standard tied-destination predicated arithmetic form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/udiv.s`
Positive encode/decode regression for `udiv` on `.s` and `.d`, with legal `movprfx` pairings and exact bytes. Integration role is standard predicated arithmetic coverage for unsigned division, including disabled-SVE decode fallback.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/udivr-diagnostics.s`
Negative counterpart for reverse unsigned divide `udivr`, with the same width restrictions, tied-destination rule, and predicate validation as `udiv-diagnostics.s`. This file mostly ensures the reverse variant shares the same front-end legality envelope.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/udivr.s`
Positive regression for `udivr` on `.s` and `.d`, again with legal `movprfx` pairings and exact encodings. It complements `udiv.s` and collectively pins forward/reverse divide opcode tables.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/udot-diagnostics.s`
Negative coverage for `udot`, checking valid accumulator/source width pairings (`.s` with `.b`, `.d` with `.h`), restricted register numbers for indexed-lane forms, lane ranges (`[0,3]` for bytes, `[0,1]` for halfwords), and predicated-`movprfx` hazard wording. This file is a strong study reference for indexed vector-lane syntax in SVE dot-product ops.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/udot.s`
Positive regression for `udot` in full-vector and indexed-lane forms, covering `z0.s, z1.b, z31.b`, `z0.d, z1.h, z31.h`, `z7.b[3]`, and `z15.h[1]`, plus legal unpredicated `movprfx`. It anchors exact encodings for both lane-indexed and full-lane dot-product variants, an area prone to lane-field bugs.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/umax-diagnostics.s`
Negative test for `umax`, covering immediate domain `[0,255]`, restricted predicates for predicated vector-vector form, and predicated-`movprfx` incompatibility for the immediate form. The file shows `umax` has both immediate and predicated register forms, each with different hazard rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/umax.s`
Positive matrix for `umax` immediate `.b` form and predicated vector-vector forms across all widths, with legal `movprfx` pairings and a legal unpredicated `movprfx` before the immediate form. One visible maintenance risk is repeated identical immediate test pairs, which increase byte coverage but also add noise if encodings ever change.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/umaxv-diagnostics.s`
Negative reduction test for `umaxv`, validating scalar destination class/width, rejecting vector destination `v0.2d`, enforcing restricted predicates, and checking `movprfx` hazards. The study takeaway is that horizontal max reduction chooses scalar destination width to match source element width.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/umaxv.s`
Positive encode/decode coverage for `umaxv` reducing `z31.{b,h,s,d}` into scalar `b0/h0/s0/d0`. It integrates as a compact reduction regression with straightforward operand patterns and exact bytes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/umin-diagnostics.s`
Negative test for `umin`, structurally mirroring `umax-diagnostics.s`: immediate bounds `[0,255]`, restricted predicates, and predicated-`movprfx` hazard on the immediate form. It exists to lock the unsigned-min variant separately from max despite near-identical operand rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/umin.s`
Positive regression for `umin` immediate `.b` and predicated vector-vector forms across all widths, with exact bytes, legal `movprfx` pairings, and repeated immediate cases similar to `umax.s`. Integration role is the unsigned-min half of the pair, guarding both immediate pretty-printing and predicated arithmetic encoding.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uminv-diagnostics.s`
Negative reduction test for `uminv`, checking invalid width/destination combinations, wrong scalar register class, restricted predicates, and `movprfx` hazards. Like `umaxv-diagnostics.s`, it documents that reduction outputs are scalar SIMD registers whose size matches the reduced element width.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uminv.s`
Positive encode/decode matrix for `uminv` from `z31.{b,h,s,d}` into scalar `b0/h0/s0/d0`, with feature gating and unknown-decode checks. It is the reduction counterpart to `umin.s` and helps keep horizontal-min encodings distinct from horizontal-max.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/umulh-diagnostics.s`
Negative test for predicated `umulh`, checking tied destination/source in the predicated form and restricted predicates. Its narrow scope reflects that `umulh` otherwise follows familiar predicated arithmetic shape across all widths.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/umulh.s`
Positive encode/decode regression for `umulh` across `.b/.h/.s/.d`, with legal `movprfx` pairings and exact bytes. Integration role is standard high-half multiply coverage for predicated tied-destination arithmetic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqadd-diagnostics.s`
Negative test for unsigned saturating add `uqadd`, covering invalid register numbers, vector-kind/width mismatches, the same immediate domains used by other saturating immediate ops (`.b` unshifted `[0,255]`; wider types permit `lsl #8` up to `65280`), and both predicated- and unpredicated-`movprfx` hazards. This file is a useful study companion to `sub-diagnostics.s` because the immediate-validation structure is nearly identical but the operation semantics differ.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqadd.s`
Positive encode/decode matrix for `uqadd` vector-vector across all widths and immediate forms across all widths, with exact bytes and legal unpredicated `movprfx` before the immediate form. It integrates as the unsigned saturating-add counterpart to the scalar-immediate arithmetic tests, and its main risk is density: many byte literals must stay synchronized with encoder table changes.
