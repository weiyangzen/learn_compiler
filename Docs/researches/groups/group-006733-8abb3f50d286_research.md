## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1h.s`
Purpose: positive MC/objdump regression for `ldnt1h` SVE/SME encodings, including canonicalization from plain `z0.h` to `{ z0.h }`. Important cases are base-only, `mul vl` offsets at bounds `[-8, 7]`, and register-offset `[x0, x0, lsl #1]`; integration depends on `llvm-mc`, `llvm-objdump`, and `FileCheck`. Risk/study note: this file is mostly about feature gating (`sve or sme`), alias printing, and keeping halfword address-scale/encoding bits distinct from sibling `ldnt1*` forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1w-diagnostics.s`
Purpose: negative coverage for `ldnt1w` parser/semantic validation. It checks VL-scaled immediate bounds, allowed result width (`.s` only), restricted predicate range `p0..p7`, single-register vector-list syntax, and movprfx hazard diagnostics. Risk/study note: this file documents several user-facing error contracts verbatim, so changes in parser wording or movprfx hazard analysis will break it.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1w.s`
Purpose: positive encoding/disassembly coverage for `ldnt1w`, mirroring the `ldnt1h` structure but for `.s` elements and `lsl #2` register-offset scaling. Dependencies are the standard SVE MC test pipeline plus feature-disable unknown-disassembly checks. Study note: compare its opcode bytes and scale factor to `ldnt1h.s` to see the element-width-driven encoding deltas.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldr-diagnostics.s`
Purpose: negative tests for SVE `ldr` of full Z and P registers. It fixes the allowed `mul vl` immediate range to `[-256, 255]` and rejects element-suffixed Z operands like `z0.b`. Risk: this file locks down that SVE `ldr zN` expects an unsuffixed scalable vector register, not lane-typed syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldr.s`
Purpose: positive encoding/disassembly checks for SVE `ldr` into Z and P registers, covering base-only and extreme VL-scaled offsets. Integration role is regression protection for both assembler acceptance and disassembler pretty-printing under `+sve/+sme` versus `-sve`. Study note: Z and P loads share the same broad addressing form but use different opcode fields.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lsl-diagnostics.s`
Purpose: exhaustive diagnostics for `lsl` immediate, predicated-immediate, predicated-register, and unpredicated wide-register forms. Important rules: immediate ranges depend on element width, destructive forms require source/destination tying, element widths must match, predicates are restricted to `p0..p7`, and certain follow-on uses after `movprfx` are rejected as unpredictable. Risk: broad diagnostic surface means parser, matcher, alias, and movprfx-state changes can regress here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lsl.s`
Purpose: positive coverage for all main SVE `lsl` encodings: immediate shifts on `.b/.h/.s/.d`, predicated immediate shifts, predicated register shifts, wide-register source forms (`z?.d` as shift counts), and MOVPRFX-compatible sequences. Study note: this is a good map of destructive vs non-destructive forms; compare opcode families `0x04...` across element widths to learn encoding layout.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lslr-diagnostics.s`
Purpose: diagnostic checks for `lslr`, the predicated register right-shift-with-left semantics form. It only validates restricted predicate range and element-width matching against a `.d` shift-count source. Risk/study note: coverage is intentionally narrow because `lslr` has fewer accepted syntactic families than `lsl`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lslr.s`
Purpose: positive encoding/disassembly coverage for `lslr` on `.b/.h/.s/.d` and MOVPRFX-compatible destructive use. Dependencies are standard MC/FileCheck plus `-sve` unknown decoding. Study note: unlike `lsl.s`, only predicated register forms appear, which highlights `lslr`’s smaller instruction family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lsr-diagnostics.s`
Purpose: diagnostic twin of `lsl-diagnostics.s` for logical right shift. It fixes immediate ranges to `[1,width]` instead of `[0,width-1]`, preserves the same destination/source tying, element-width, restricted-predicate, and movprfx rules. Risk: boundary semantics are easy to break because `#0` is invalid for `lsr` but valid for `lsl`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lsr.s`
Purpose: positive MC coverage for `lsr` immediate, predicated immediate, predicated register, wide-register shift-count, and MOVPRFX-compatible forms. Integration role is to pin both encoding bytes and disassembler canonical forms at the valid extrema like `#8/#16/#32/#64`. Study note: compare directly with `lsl.s` to see operand-shape parity but different immediate legality and opcode fields.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lsrr-diagnostics.s`
Purpose: negative checks for `lsrr`, validating restricted predicate range and element-width matching only. Dependencies are just `llvm-mc` diagnostics with `+sve`. Study note: like `lslr-diagnostics.s`, it documents the minimal semantic checks for this register-register predicated shift family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lsrr.s`
Purpose: positive encoding coverage for `lsrr` across `.b/.h/.s/.d` plus MOVPRFX-compatible destructive sequences. Risk: the file is compact, so any accidental aliasing or opcode collision with `lslr`/`lsr` is likely to show up here quickly.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/mad-diagnostics.s`
Purpose: diagnostic coverage for predicated ternary `mad`. It enforces `p0..p7` and matching element widths across destination and multiplicands. Study note: this file is a minimal matcher contract for the ternary arithmetic family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/mad.s`
Purpose: positive tests for `mad` on `.b/.h/.s/.d` plus MOVPRFX-compatible sequences. Integration role is to pin encodings for predicated destructive multiply-add and verify canonical disassembly. Risk: because MOVPRFX legality matters for destructive ternary ops, this file helps guard the prefix-state machine.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/matrix-multiply-fp-diagnostics.s`
Purpose: negative coverage for two extra-feature SVE groups: `fmmla` under `+f32mm/+f64mm`, and `ld1ro{b,h,w,d}` scalar-broadcast loads. It validates matched element widths, immediate range/multiplicity `[-256,224] step 32`, restricted predicates, and required scalar-index shifts per data width. Study note: this file is a compact spec for feature-extended SVE load and matrix-multiply operand rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/matrix-multiply-fp32.s`
Purpose: positive single-case encoding check for `fmmla z0.s, z1.s, z2.s` requiring `+sve,+f32mm` and explicitly rejecting plain AArch64 and `+sme` alone. Risk: this locks feature gating tightly; if SME later gains matching acceptance semantics, this test would need updating.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/matrix-multiply-fp64.s`
Purpose: positive coverage for `fmmla .d`, `ld1ro*` scalar-broadcast loads, and 128-bit-lane interleave/zip/unzip/transposes (`zip1/2`, `uzp1/2`, `trn1/2`) under `+f64mm`. Important symbols/configuration are immediate boundary cases, list/plain-operand aliases for `ld1ro*`, and required error text `f64mm sve or sme` for the 128-bit shuffle ops. Study note: this file shows that `f64mm` extends both arithmetic and data-movement syntax, not just FMMLA.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/matrix-multiply-int8-diagnostics.s`
Purpose: negative tests for `ummla/smmla/usmmla`, `usdot`, and `sudot` under `+i8mm`. It validates element widths, restricted indexed vector register class `z0.b..z7.b`, lane ranges `[0,3]`, and the special rule that predicated `movprfx` cannot prefix these instructions. Risk: multiple custom diagnostics here are tied to matrix-multiply extension semantics rather than generic SVE rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/matrix-multiply-int8.s`
Purpose: positive encoding/disassembly coverage for int8 matrix-multiply and dot-product instructions with `+i8mm`. It also checks that unpredicated `movprfx` is the valid prefixing form. Study note: the file separates vector-form and indexed-form dot products cleanly, which helps when tracing matcher tables.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/mla-diagnostics.s`
Purpose: negative matcher coverage for predicated ternary `mla`. It enforces restricted predicates and element-width agreement. Integration role: basic parser contract for the arithmetic family around `mla/mls/mad/msb`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/mla.s`
Purpose: positive encoding coverage for `mla` across four element widths plus MOVPRFX-compatible destructive use. Risk/study note: compare with `mad.s` and `mls.s`; these files mainly differ by opcode field while sharing operand constraints.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/mls-diagnostics.s`
Purpose: negative tests for `mls`, mirroring `mla-diagnostics.s`. It keeps the restricted-predicate and width-matching error contracts stable. Study note: this file exists to ensure mnemonic-specific matcher tables do not accidentally share wrong diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/mls.s`
Purpose: positive encoding/disassembly checks for `mls` on `.b/.h/.s/.d` and MOVPRFX compatibility. Dependencies are standard MC round-trip tools. Risk: destructive ternary instructions are sensitive to prefix-state handling, so this complements `mla.s` and `msb.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/mov-diagnostics.s`
Purpose: broad negative coverage for SVE `mov` forms: scalar-to-Z copies, predicated copies from GPR/SIMD scalar lanes, immediates, lane-extract forms, and movprfx hazards. Important rules include allowed scalar widths by destination element size, immediate representability ranges, lane bounds by element width, unpredicated Z-to-Z only for `.d`, and many follow-on unpredictability cases after `movprfx`. Risk: this is one of the densest semantic test files in the set because `mov` spans many aliases and encoding families.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/mov.s`
Purpose: positive coverage for nearly every SVE `mov` family: scalar broadcast from GPR/SP, Z-to-Z alias, immediate splats with canonical signed rendering, predicated immediate splats, merging (`/m`) forms, predicate copies, indexed lane broadcast aliases, and MOVPRFX compatibility. Study note: this file is a key reference for alias canonicalization; many source spellings intentionally disassemble to different printed forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/movprfx-diagnostics.s`
Purpose: targeted diagnostics for `movprfx` prefix legality. It checks invalid suffixed unpredicated forms, destination mismatch with following destructive ops, non-destructive use of destination in later operands, predicate mismatch, element-size mismatch, rejection of predicated prefixes before non-predicated ops, and correct one-instruction prefix scoping after failure. Risk: this file documents the assembler’s movprfx state machine more directly than any mnemonic-specific test.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/movprfx.s`
Purpose: positive regression for standalone `movprfx`, especially the architectural exception allowing it to prefix `hlt`/`brk`, plus confirmation that a successful prefix does not leak to later instructions. Integration role: complements the diagnostic file by validating permitted consumption and state reset. Study note: the header comment lists destructive instructions whose dedicated files embed additional movprfx tests.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/movs.s`
Purpose: positive tests for `movs`, the flag-setting predicate move alias family. It verifies plain and zeroing predicate forms for `p0/p15`. Risk/study note: tiny file, but it distinguishes `movs` encodings from plain `mov` predicate copies.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/msb-diagnostics.s`
Purpose: negative matcher coverage for predicated ternary `msb`. It only enforces restricted predicates and matching element widths. Study note: `msb` shares the same operand discipline as `mla/mls/mad`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/msb.s`
Purpose: positive encoding/disassembly coverage for `msb` on all element widths with MOVPRFX-compatible destructive sequences. Risk: helps guard mnemonic/opcode mix-ups inside the ternary arithmetic table.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/mul-diagnostics.s`
Purpose: negative coverage for both immediate and predicated vector `mul`. It fixes signed immediate bounds `[-128,127]`, requires tied destination/source operands in destructive forms, enforces restricted predicates, and rejects predicated `movprfx` before immediate `mul`. Study note: this file mixes generic SVE constraints with the special prefix rule for immediate multiplication.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/mul.s`
Purpose: positive coverage for predicated vector `mul` and immediate `mul` across element widths, including extremal immediates and MOVPRFX-compatible sequences. Integration role: locks both arithmetic encodings and the signed-immediate pretty-printing behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/nand-diagnostics.s`
Purpose: diagnostic checks for predicate `nand`. It requires `.b` predicate element suffixes and zeroing behavior (`p?/z`) only. Risk/study note: predicate-logic mnemonics have strict suffix/mode rules unlike Z-register logical ops.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/nand.s`
Purpose: positive encoding coverage for predicate `nand` on `p0` and `p15`. Dependencies are standard MC/FileCheck. Study note: compare with `nor.s`, `nands.s`, and `nors.s` to see related opcode-field changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/nands-diagnostics.s`
Purpose: negative matcher coverage for flag-setting predicate `nands`. It mirrors `nand-diagnostics.s` by enforcing `.b` predicates and zeroing-only behavior. Integration role: keeps mnemonic-specific diagnostics stable for the flag-setting variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/nands.s`
Purpose: positive tests for `nands` encoding/disassembly. Study note: this is the predicate-logic analogue of `movs`/`orrs` style flag-setting forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/neg-diagnostics.s`
Purpose: negative tests for predicated unary `neg`. It checks destination/source element-size matching, required predicate suffix (`/m`), and restricted predicate range. Risk: this file distinguishes parser errors for missing `/m` from semantic predicate-range failures.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/neg.s`
Purpose: positive encoding coverage for `neg` across `.b/.h/.s/.d`, low/high restricted predicates, and MOVPRFX-compatible destructive use. Study note: a compact example of a predicated unary destructive SVE op.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/nor-diagnostics.s`
Purpose: diagnostic twin of `nand-diagnostics.s` for predicate `nor`. It enforces `.b` predicate typing and zeroing-only mode. Risk: keeps predicate-logic syntax distinct from vector NOR/ORN forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/nor.s`
Purpose: positive encoding/disassembly checks for predicate `nor`. Integration role: one of several tiny files that collectively pin predicate-logic encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/nors-diagnostics.s`
Purpose: negative matcher coverage for flag-setting predicate `nors`, mirroring `nor-diagnostics.s`. Study note: it exists mainly to preserve the correct mnemonic-specific error path.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/nors.s`
Purpose: positive tests for `nors` encoding/disassembly. Risk: small but important for distinguishing flag-setting predicate logic from non-flag-setting counterparts.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/not-diagnostics.s`
Purpose: negative coverage for vector `not` with restricted predicates and element-width matching. It rejects `p8/m` and mismatched source/destination suffixes. Study note: vector `not` shares unary predicated rules with `neg`, unlike predicate `not` which is a separate family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/not.s`
Purpose: positive encoding/disassembly checks for vector `not` on Z registers and predicate `not` on P registers, plus MOVPRFX-compatible vector cases. Integration role: demonstrates that the same mnemonic spans distinct Z and P instruction classes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/nots.s`
Purpose: positive coverage for predicate `nots`, the flag-setting predicate-negation form. Study note: pairs naturally with `movs`, `orrs`, `nands`, `nors`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/orn-diagnostics.s`
Purpose: negative tests for vector immediate `orn`, predicate `orn`, and movprfx hazards. It validates logical-immediate encodability, destructive source/dest tying, `.b`-only predicate typing plus zeroing mode, and rejection after predicated `movprfx`. Risk: because `orn` disassembles through complemented `orr` aliases, matcher and printer changes can be subtle here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/orn.s`
Purpose: positive encoding/disassembly checks for immediate `orn` aliases that canonicalize to `orr` with complemented immediates, predicate `orn`, and a MOVPRFX-compatible vector case. Study note: this file is mainly about alias normalization rather than raw mnemonic preservation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/orns-diagnostics.s`
Purpose: diagnostic twin for predicate `orns`, enforcing `.b` predicates and zeroing-only behavior. Integration role: keeps the flag-setting predicate-logic parser strict.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/orns.s`
Purpose: positive encoding tests for predicate `orns`. Study note: together with `orrs.s`, it shows how predicate logical ops collapse to `movs` when both sources are identical.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/orr-diagnostics.s`
Purpose: broad negative coverage for vector immediate/register `orr`, predicated vector `orr`, predicate `orr`, and movprfx hazards. It validates logical-immediate encodability, tied destructive operands, element-width matching, restricted predicates, `.b`-only predicate-logic typing, zeroing-only predicate mode, and alias-sensitive movprfx unpredictability cases. Risk: especially sensitive to alias selection between `orr` and `mov`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/orr.s`
Purpose: positive coverage for immediate `orr`, register `orr`, aliasing to `mov` for identical operands, predicated vector `orr`, predicate `orr` aliasing to `mov`, and MOVPRFX-compatible destructive use. Study note: this is one of the clearest files for learning LLVM’s canonical disassembly choices for SVE aliases.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/orrs-diagnostics.s`
Purpose: diagnostic coverage for predicate `orrs`, enforcing `.b` predicate typing and zeroing-only behavior. Risk: small but necessary to keep flag-setting predicate logic distinct from plain `orrs` spelling mistakes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/orrs.s`
Purpose: positive tests for predicate `orrs`, including aliasing to `movs` when both operands match. Study note: this is the flag-setting predicate equivalent of `orr.s` alias behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/orv-diagnostics.s`
Purpose: negative tests for vector-reduction `orv`. It constrains valid scalar destinations (`b/h/s/d`), matching source widths, restricted unsuffixed predicates `p0..p7`, and movprfx incompatibility. Risk: reduction ops have unusual scalar destinations, so width validation is the main semantic edge here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/orv.s`
Purpose: positive encoding/disassembly coverage for `orv` reductions from Z vectors to scalar `b/h/s/d` destinations. Integration role: regression test for reduction opcode family and feature gating.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/pfalse-diagnostics.s`
Purpose: diagnostic checks for `pfalse`. It enforces `.b`-only typing and valid predicate-as-counter aliases only up to `pn15.b`. Study note: this file captures both regular predicate and `pn` alias validation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/pfalse.s`
Purpose: positive encoding test for `pfalse p15.b`. Risk/study note: tiny file, but it anchors the dedicated opcode for the all-false predicate initializer.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/pfirst-diagnostics.s`
Purpose: negative coverage for `pfirst`, ensuring the controlling predicate is unsuffixed and unqualified, and that the destination predicate is tied to the source predicate operand. Risk: predicate-iteration instructions have atypical operand conventions that are easy to misparse.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/pfirst.s`
Purpose: positive encoding/disassembly checks for `pfirst` on `p0` and `p15`. Integration role: pins the tied-operand predicate iteration encoding.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/pnext-diagnostics.s`
Purpose: negative matcher coverage for `pnext`. It rejects suffixed controlling predicates and enforces tied destination/source predicate operands. Study note: this mirrors `pfirst-diagnostics.s` but for the next-active-lane iterator.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/pnext.s`
Purpose: positive tests for `pnext` across `.b/.h/.s/.d`, with `p15` as the controlling predicate. Risk: useful for confirming that the destination element suffix is carried through while the controlling predicate stays unsuffixed.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/predicate-as-counter-aliases.s`
Purpose: alias coverage for `pnN` predicate-as-counter spellings in loads/stores, moves, and `pfalse`. It verifies they canonicalize to ordinary `pN` operands in disassembly and share encodings. Study note: this file is about parser aliasing only; it does not introduce distinct opcodes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfb-diagnostics.s`
Purpose: extensive negative coverage for byte-prefetch `prfb`. It validates prefetch hint parsing, scalar+VL immediate bounds, scalar index register restrictions, scalar+vector addressing forms, vector+immediate bounds `[0,31]`, restricted predicates, and movprfx incompatibility. Risk: prefetch instructions have many address syntaxes, so this file is a key contract for operand matcher specificity.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfb-sve-only.s`
Purpose: positive tests for `prfb` addressing modes that are legal only in non-streaming SVE, not SME streaming mode. Important cases include scalar+vector `z.s/z.d` indexed addressing and vector-base immediate forms. Study note: feature gating here is `requires: sve`, not `sve or sme`, which distinguishes streaming restrictions from core SVE support.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfb.s`
Purpose: positive coverage for general `prfb` under `+sve/+sme`: all 16 prefetch-hint encodings and VL-scaled scalar addressing bounds. Integration role: it anchors mnemonic/immediate-name mapping (`pldl1keep` etc.) plus canonical disassembly for raw numeric hints.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfd-diagnostics.s`
Purpose: negative coverage for doubleword-prefetch `prfd`. It mirrors `prfb-diagnostics.s` but with doubleword-specific address scaling: scalar register shift `lsl #3`, vector-index shift rules, and vector-base immediate multiples of 8 up to 248. Study note: the file makes data-size-dependent addressing rules explicit.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfd-sve-only.s`
Purpose: positive SVE-only tests for `prfd` addressing modes disallowed in streaming mode. It covers `z.s`/`z.d` scalar+vector indices with `uxtw/sxtw/lsl #3` and vector-base offsets up to `#248`. Risk: these cases are primarily about precise address-shift validation and feature gating.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfd.s`
Purpose: positive general `prfd` coverage for all hint encodings and VL-scaled scalar addressing bounds. Study note: compare with `prfb.s/prfh.s/prfw.s`; only the size-specific address-scale bits differ.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfh-diagnostics.s`
Purpose: negative coverage for halfword-prefetch `prfh`. It validates hint parsing, scalar-index scaling `lsl #1`, vector-index rules for `z.s/z.d`, vector-base immediates as multiples of 2 in `[0,62]`, restricted predicates, and movprfx incompatibility. Risk: halfword forms are especially prone to off-by-one/off-by-scale matcher bugs.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfh-sve-only.s`
Purpose: positive SVE-only tests for `prfh` non-streaming addressing forms. It covers `uxtw/sxtw/lsl #1` vector indexing and vector-base offsets up to `#62`. Study note: useful side-by-side with `prfd-sve-only.s` and `prfw-sve-only.s` to learn size-scaled address encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfh.s`
Purpose: positive general `prfh` coverage for all hint spellings/numbers and VL-scaled scalar addressing bounds. Integration role: generic prefetch mnemonic-to-hint mapping plus halfword-specific opcode verification.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfw-diagnostics.s`
Purpose: negative coverage for word-prefetch `prfw`. It enforces hint parsing, scalar-index shift `lsl #2`, vector-index shift rules, vector-base immediates as multiples of 4 in `[0,124]`, restricted predicates, and movprfx hazards. Risk: this file combines both generic prefetch validation and size-specific addressing semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfw-sve-only.s`
Purpose: positive SVE-only tests for `prfw` addressing modes not valid in SME streaming mode. It covers `uxtw/sxtw/lsl #2` vector indexing and vector-base immediate offsets up to `#124`. Study note: this is the word-sized sibling of `prfh-sve-only.s`/`prfd-sve-only.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfw.s`
Purpose: positive general `prfw` coverage for all prefetch hints and VL-scaled scalar addressing bounds. Integration role: shared prefetch mnemonic/hint mapping with word-sized opcode selection.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ptest-diagnostics.s`
Purpose: negative tests for `ptest`, enforcing an unsuffixed first predicate operand and `.b`-typed second predicate source only. Risk/study note: predicate test instructions use mixed predicate typing conventions that differ from ordinary predicate logic ops.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ptest.s`
Purpose: positive encoding/disassembly checks for `ptest` with unsuffixed controlling `p15` and `.b` source predicates. Integration role: pins the basic predicate-test opcode and accepted operand shape.
