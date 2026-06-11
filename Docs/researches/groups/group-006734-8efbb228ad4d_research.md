## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ptrue-diagnostics.s`
Negative MC test for `ptrue` parser diagnostics; `RUN` uses `llvm-mc -triple=aarch64 -show-encoding -mattr=+sve` piped to `FileCheck` and checks bad pattern names (`vl512`, `vl9`) plus invalid numeric patterns (`#-1`, `#32`, `#all`). It integrates with AArch64 SVE operand validation, and the main risk is brittleness to exact error strings and line-relative checks; study note: named pattern parsing and immediate-range checking are distinct paths.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ptrue.s`
Positive encoding/disassembly test for `ptrue`; key checks cover element widths `.b/.h/.s/.d`, omitted-pattern aliasing, named patterns (`pow2`, `vl*`, `mul3`, `mul4`, `all`), raw immediates `#14..#28`, feature gating (`sve or sme`), and unknown decoding when SVE is disabled. It depends on `llvm-mc`, `llvm-objdump`, and `FileCheck`, and serves as canonical coverage for encoding bytes plus assembler/disassembler normalization; risk is alias churn (`all` pretty-prints without an explicit pattern).

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ptrues-diagnostics.s`
Negative diagnostic coverage for `ptrues`, mirroring `ptrue` but for the streaming predicate form; it validates rejection of invalid pattern spellings and out-of-range immediate patterns. Integration role is to pin parser behavior for the `ptrues` mnemonic specifically; study note: there is no `#all` case here, so coverage is narrower than `ptrue-diagnostics`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ptrues.s`
Positive MC test for `ptrues`; it exercises the same pattern/immediate space as `ptrue.s`, but the encodings differ in the opcode bits (`0x19/0x59/0x99/0xd9` lanes) and `all` again aliases to the no-pattern spelling. It anchors assembler, objdump, and feature-gate behavior for the `ptrues` instruction; risk is mostly exact pretty-print and byte-pattern sensitivity.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/punpkhi-diagnostics.s`
Small negative test for `punpkhi`; it checks invalid predicate register width combinations such as destination `.b` and mismatched `.s/.h`. This documents that `punpkhi` expects a legal widening predicate register pair; risk is low but coverage is intentionally narrow.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/punpkhi.s`
Positive encoding test for `punpkhi`; only valid `.h <- .b` forms are exercised for `p0` and `p15`, with feature gating against `sve or sme` and unknown decode coverage. It integrates as a minimal opcode-locking test for this unpack-high predicate operation; study note: only one legal width progression is shown.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/punpklo-diagnostics.s`
Negative diagnostic twin for `punpklo`; it validates the same invalid width failures as `punpkhi-diagnostics.s`. Integration role is operand-class enforcement for the low-half unpack variant; risk is missing broader malformed-register cases.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/punpklo.s`
Positive MC test for `punpklo`; valid `.h <- .b` encodings are checked for low unpack, along with standard feature-gate and unknown-disassembly checks. It complements `punpkhi.s` by distinguishing only the opcode bit that selects low vs high unpack.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rbit-diagnostics.s`
Negative test for predicated `rbit`; it verifies the restricted predicate requirement `p0..p7` without element suffix by rejecting `p8/m`. This is parser-level guard coverage for a common SVE constraint; risk is dependence on the exact restricted-predicate diagnostic wording.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rbit.s`
Positive test for predicated vector `rbit`; it covers `.b/.h/.s/.d` encodings, feature gating, unknown decode, and explicit `movprfx` compatibility sequences. It integrates with both instruction encoding and post-`movprfx` safety rules; study note: unlike diagnostics files for some ops, here the positive file only checks legal `movprfx` pairings.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rdffr-diagnostics.s`
Negative test for `rdffr`; it rejects `.h/.s/.d` predicate destinations, showing that only `.b` destinations are legal. The file pins operand-width diagnostics for the first-fault register read; risk is that no malformed predicated two-operand form is checked here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rdffr.s`
Positive test for `rdffr`; it covers unpredicated and predicated `.b` forms, but notably requires `sve` only, not `sve or sme`, so the `+sme` run is expected to fail. This file is important for feature-gate separation between base SVE and SME; study note: it also distinguishes two opcode forms (`p0.b` vs `p0.b, p0/z`).

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rdffrs-diagnostics.s`
Negative coverage for `rdffrs`; it proves there is no unpredicated form and that only `.b` predicate destinations are accepted in the predicated syntax. Integration role is to keep assembler syntax separation between `rdffr` and `rdffrs` stable.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rdffrs.s`
Positive test for `rdffrs`; only predicated `.b` forms are encoded and the feature gate is `sve` only, matching `rdffr`’s non-SME availability. It locks the specific opcode bytes for the “set FFR” read variant and disassembler spelling.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rdvl-diagnostics.s`
Negative parser test for `rdvl`; it validates the signed immediate range `[-32, 31]` and rejects register operands in the immediate slot. This anchors a scalar-immediate-only syntax path; risk is narrow coverage of destination register legality.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rdvl.s`
Positive test for `rdvl`; it covers zero, positive max, negative min, and `xzr` destination cases with `sve or sme` gating and unknown disassembly fallback. It integrates as one of the few scalar SVE/SME instructions in the set; study note: printed immediates are forced decimal via `--no-print-imm-hex`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rev-diagnostics.s`
Negative `movprfx`-hazard test for unpredicated `rev`; both predicated and unpredicated `movprfx` predecessors are rejected as unpredictable. This is not operand validation but sequencing validation in the assembler’s hazard checker.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rev.s`
Positive test for `rev`; it covers `.b/.h/.s/.d` encodings and legal `movprfx` compatibility examples in the positive stream. It serves as the baseline byte/disassembly coverage for the unpredicated reverse operation; risk is that the mnemonic’s legality after `movprfx` is split across this file and the diagnostics twin.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/revb-diagnostics.s`
Negative test for `revb`; it enforces restricted predicates (`p0..p7`) and rejects illegal `.b` element width for the operation. This documents that byte-reversal only starts at `.h` and above in predicated form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/revb.s`
Positive test for `revb`; valid widths are `.h/.s/.d`, and the file also checks legal `movprfx` adjacency plus standard encoding/disassembly paths. It complements `revh`/`revw` by showing the first level of lane-size restriction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/revh-diagnostics.s`
Negative `revh` test; it rejects restricted-predicate violations and illegal widths `.b` and `.h`, implying valid widths start at `.s`. Integration role is operand-width enforcement for the halfword-reversal variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/revh.s`
Positive test for `revh`; it only exercises `.s` and `.d` forms, with standard feature-gate and `movprfx` compatibility checks. Study note: the progressive narrowing of legal widths across `revb`/`revh`/`revw` is visible directly from these files.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/revw-diagnostics.s`
Negative `revw` coverage; it rejects `p8/m` and illegal widths `.b/.h/.s`, leaving `.d` as the only valid class. It primarily documents the width lattice for the word-reversal variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/revw.s`
Positive test for `revw`; only the `.d` form is valid and checked, alongside legal `movprfx` sequences. It is a minimal opcode lock for the most restricted reverse variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sabd-diagnostics.s`
Negative parser test for `sabd`; it only checks the restricted predicate rule by rejecting `p8/m`. Integration role is straightforward operand-class validation for predicated arithmetic instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sabd.s`
Positive test for `sabd`; it covers `.b/.h/.s/.d` encodings, feature gating, unknown decode, and legal `movprfx` sequences where destination and tied source match. Study note: `z4.d, p7/m, z4.d, z31.d` shows the tied-destination convention used repeatedly in SVE arithmetic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/saddv-diagnostics.s`
Negative reduction test for `saddv`; it rejects wrong destination/source width combinations, invalid `.d` source width, restricted-predicate violations, and post-`movprfx` use as unpredictable. This file is useful because it captures both width coupling (`d0` result only for certain source widths) and sequencing hazards.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/saddv.s`
Positive `saddv` coverage; it exercises legal reductions from `z31.b/.h/.s` into `d0`, plus standard feature and unknown-disassembly checks. Integration role is reduction-op encoding lock; study note: there is intentionally no `.d` source form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/scvtf-diagnostics.s`
Negative test for predicated `scvtf`; it rejects unsupported source/destination width pairings and restricted predicate `p8/m`. This pins the conversion-width matrix rather than simple mnemonic presence.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/scvtf.s`
Positive test for `scvtf`; it enumerates all legal visible width combinations (`h<-h/s/d`, `s<-s/d`, `d<-s/d`) and legal `movprfx` usage. It integrates as a dense conversion-matrix spec backed by exact encodings; risk is high sensitivity to alias/pretty-print changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sdiv-diagnostics.s`
Negative `sdiv` test; it rejects `.b/.h` widths, enforces tied destination/source operands, and requires restricted predicates `p0..p7`. This documents a common predicated binary-arithmetic operand contract.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sdiv.s`
Positive `sdiv` coverage; it checks only legal `.s/.d` forms and legal `movprfx` adjacency. Integration role is encoding and tie-behavior confirmation for signed division.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sdivr-diagnostics.s`
Negative `sdivr` twin to `sdiv-diagnostics`; it enforces the same width, tied-operand, and predicate restrictions for the reversed divide form. This keeps parser rules aligned across the opcode pair.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sdivr.s`
Positive test for `sdivr`; only `.s/.d` forms are legal, and the file mirrors `sdiv.s` with different opcode bytes plus legal `movprfx` examples. Study note: it is primarily a byte-level distinction from `sdiv`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sdot-diagnostics.s`
Negative coverage for `sdot`; it validates legal accumulator widths (`.s` with `.b`, `.d` with `.h`), rejects illegal indexed-vector base registers, checks lane ranges `[0,3]` or `[0,1]`, and marks predicated `movprfx` predecessors as unpredictable. This is one of the richer diagnostics files because it spans width rules, lane indexing, restricted indexed-register classes, and sequencing hazards.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sdot.s`
Positive `sdot` test; it covers vector-vector and indexed-vector forms for `.s` and `.d` accumulators, with feature gating and unpredicated `movprfx` compatibility. It integrates as canonical dot-product encoding coverage; risk is exact lane-printing stability.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sel-diagnostics.s`
Negative test for `sel`; it rejects predicate operands that incorrectly carry element qualifiers (`p0.b`, `p0.q`) for both vector and predicate destinations, and checks `movprfx` unpredictability after `sel`. This captures the unusual rule that the controlling predicate is unqualified even when data operands are qualified.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sel.s`
Positive `sel` test; it shows that some `sel` forms canonicalize to `mov` in disassembly when both data sources are the same, while other forms print as `sel`. It is important for aliasing behavior, encoding stability across predicate/vector forms, and feature gating; study note: this file is more about pretty-print canonicalization than raw mnemonic preservation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/setffr.s`
Minimal positive test for `setffr`; it checks one encoding and, importantly, that the instruction requires `sve` only rather than `sve or sme`. Integration role is a feature-gate sentinel for FFR state mutation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/smax-diagnostics.s`
Negative test for `smax`; it validates signed immediate range `[-128,127]`, restricted predicate use for predicated vector-vector forms, and predicated-`movprfx` hazard for the immediate form. This file spans both the immediate and predicated binary variants of the mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/smax.s`
Positive `smax` coverage; it includes immediate forms for all widths, predicated vector-vector forms for all widths, and legal `movprfx` examples for both predicated and immediate variants. It integrates as a broad encoding matrix with alias-free pretty-printing because immediates are forced decimal.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/smaxv-diagnostics.s`
Negative reduction test for `smaxv`; it rejects width mismatches, invalid vector destinations like `v0.2d`, restricted-predicate misuse, and post-`movprfx` hazards. This mirrors `saddv`/`sminv` but with full width coverage including valid `.d` reduction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/smaxv.s`
Positive test for `smaxv`; it covers reductions from `.b/.h/.s/.d` into scalar `b0/h0/s0/d0` respectively, with standard feature and unknown-disassembly checks. It serves as the opcode matrix for signed max reduction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/smin-diagnostics.s`
Negative `smin` twin to `smax-diagnostics`; it checks the same immediate range, restricted predicate, and predicated-`movprfx` hazard behavior. Integration role is symmetry coverage for the min opcode.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/smin.s`
Positive `smin` coverage; structurally identical to `smax.s`, but with distinct opcode bytes for immediate and predicated forms. Study note: this file is best read in parallel with `smax.s` to understand opcode deltas.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sminv-diagnostics.s`
Negative reduction test for `sminv`; it mirrors `smaxv-diagnostics.s` with width, destination, predicate, and `movprfx` hazard checks. It keeps parser and hazard rules symmetric for min reduction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sminv.s`
Positive `sminv` test; it covers legal scalar result widths for `.b/.h/.s/.d` source vectors and standard MC feature/unknown checks. Integration role is signed min reduction encoding coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/smulh-diagnostics.s`
Negative test for `smulh`; it enforces the tied-destination rule and restricted predicate requirement. Coverage is intentionally small because width legality is broad and already implied by the positive file.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/smulh.s`
Positive `smulh` coverage; it tests `.b/.h/.s/.d` encodings plus legal `movprfx` sequences. It integrates as another tied-destination arithmetic opcode lock.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/splice-diagnostics.s`
Negative coverage for `splice`; it rejects untied destination/source operands, mismatched element widths, restricted-predicate misuse, and predicated-`movprfx` predecessor hazards. This is a good study file for the special predicate syntax without `/m` or `/z`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/splice.s`
Positive `splice` test; it covers all widths with the plain predicate operand and one legal unpredicated `movprfx` sequence. Integration role is encoding coverage for lane-splice semantics and tied-operand normalization.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqadd-diagnostics.s`
Large negative test for `sqadd`; it covers bad registers, bad vector kind qualifiers, width mismatches, immediate encoding constraints by element size, and both predicated/unpredicated `movprfx` hazards for immediate and register forms. This file is especially valuable because it documents the immediate encoding model: `.b` allows only `[0,255]`, wider types also allow `lsl #8` / multiples of 256 up to 65280.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqadd.s`
Positive `sqadd` matrix; it exercises register-register saturating add for all widths plus immediate forms, including canonicalization of `#255, lsl #8` to `#65280` on wider widths. It integrates as both encoding and assembler pretty-print coverage for saturating immediate folding.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecb-diagnostics.s`
Negative test for `sqdecb`; it validates destination register classes (`x` only for scalar result), optional paired `w` operand matching the destination, `mul #imm` range `[1,16]`, and predicate-pattern validation. It documents the unusual pattern/immediate syntax shared by the scalar/vector increment-decrement family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecb.s`
Positive `sqdecb` coverage; it spans 64-bit scalar form, mixed `x0,w0` form, aliases where `all` and `mul #1` disappear in disassembly, `pow2`, named `vl*` patterns, and raw numeric patterns `#14..#28`. This file is effectively the specification surface for the `sqdec*` pattern-encoded scalar-decrement family; risk is high pretty-print brittleness.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecd-diagnostics.s`
Negative `sqdecd` test; it mirrors `sqdecb-diagnostics.s` but also validates vector `.d` forms and `movprfx` hazards on those vector forms. Integration role is width-specific operand validation for decrement-by-dword semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecd.s`
Positive `sqdecd` matrix; it covers scalar 64-bit form, mixed `x/w` form, vector `.d` form, aliases, named patterns, raw numeric patterns, and legal unpredicated `movprfx` sequences before vector forms. Study note: this family uses distinct opcode regions for scalar vs vector destinations while sharing the same pattern vocabulary.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdech-diagnostics.s`
Negative `sqdech` coverage; it follows the same destination/matching-operand/pattern/multiplier structure as `sqdecd`, but for vector `.h` semantics and related `movprfx` hazards. It mainly exists to pin width-specific acceptance.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdech.s`
Positive `sqdech` test; it covers scalar `x`, mixed `x/w`, vector `.h`, aliases, `pow2`, `vl*`, and numeric pattern encodings. Integration role is complete opcode coverage for the halfword decrement member of the family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecp-diagnostics.s`
Negative test for `sqdecp`; it validates scalar/vector destination classes, optional `w` partner rules, and strict predicate operand qualification (`pN.b/h/s/d`, not bare `p0`, not `/z`, not `.q`). It also checks the usual predicated-`movprfx` unpredictability for the vector form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecp.s`
Positive `sqdecp` coverage; it shows scalar forms parameterized by predicate element size and vector forms where bare `p0` canonicalizes to `p0.h/.s/.d` based on destination width. This file is important for disassembly canonicalization around predicate width inference.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecw-diagnostics.s`
Negative `sqdecw` test; it mirrors the other `sqdec*` diagnostics with width-specific rejection (`z0.d` invalid here), `x/w` pairing, `mul #imm`, pattern validation, and vector `movprfx` hazards. Integration role is width-specialized operand policing.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecw.s`
Positive `sqdecw` matrix; it covers scalar `x`, mixed `x/w`, vector `.s`, aliases, `pow2`, named `vl*`, numeric patterns, and legal unpredicated `movprfx` before vector forms. Study note: the printed mnemonic keeps the width suffix semantic even when the pattern aliases away.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincb-diagnostics.s`
Negative `sqincb` test; it is the increment analogue of `sqdecb-diagnostics.s`, enforcing destination class, `x/w` matching, multiplier range, and pattern validation. This file shows the increment/decrement parser is structurally shared with opcode-specific bytes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincb.s`
Positive `sqincb` coverage; it mirrors `sqdecb.s` with increment semantics, alias folding of `all` and `mul #1`, and the same visible pattern vocabulary. Integration role is to lock the increment opcode family separately from decrement.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincd-diagnostics.s`
Negative `sqincd` coverage; it mirrors `sqdecd-diagnostics.s` for increment-by-dword forms, including vector hazards after predicated `movprfx`. Study note: the diagnostics show that vector form legality depends on the mnemonic’s width suffix.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincd.s`
Positive `sqincd` matrix; it covers scalar `x`, mixed `x/w`, vector `.d`, aliasing, pattern tables, and legal `movprfx` use before vector forms. The file is structurally almost identical to `sqdecd.s`, making it a useful opcode-delta comparison target.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqinch-diagnostics.s`
Negative `sqinch` test; it applies the same family rules to halfword increment, including vector `.h` `movprfx` hazards. Integration role is purely width-specific validation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqinch.s`
Positive `sqinch` coverage; it spans scalar `x`, mixed `x/w`, vector `.h`, aliasing, and pattern encodings. It serves as full MC coverage for the halfword increment member of the family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincp-diagnostics.s`
Negative test for `sqincp`; it validates scalar/vector destinations, predicate qualification rules, and rejects predicated-`movprfx` predecessors for vector form. This is the increment counterpart to `sqdecp-diagnostics.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincp.s`
Positive `sqincp` coverage; like `sqdecp.s`, it shows scalar forms keyed by predicate element width and vector forms where predicate width is inferred/canonicalized from destination width. It is useful for studying predicate-width-dependent scalar counters.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincw-diagnostics.s`
Negative `sqincw` coverage; it mirrors `sqdecw-diagnostics.s` for increment, including vector `.s` hazards after predicated `movprfx`. It keeps the parser rules symmetric across inc/dec forms.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincw.s`
Positive `sqincw` matrix; it covers scalar `x`, mixed `x/w`, vector `.s`, aliases, `pow2`, named `vl*`, numeric patterns, and legal unpredicated `movprfx` before vector forms. Study note: the family files collectively document how pattern encodings are reused across all lane widths.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqsub-diagnostics.s`
Large negative test for `sqsub`; it is the saturating-subtract mirror of `sqadd-diagnostics.s`, covering bad registers, bad kind qualifiers, width mismatches, element-size-dependent immediate encoding rules, and both predicated/unpredicated `movprfx` hazards. It anchors the same immediate-folding model as `sqadd`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqsub.s`
Positive `sqsub` matrix; it covers register-register and immediate forms for all widths, including canonicalization of widened immediates to `#65280`. Integration role is opcode/pretty-print coverage for saturating subtract.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1b-diagnostics.s`
Extensive negative load/store test for `st1b`; it validates `mul vl` immediate range `[-8,7]`, restricted predicate usage, vector-list syntax, scalar+scalar and scalar+vector addressing constraints, vector+immediate index range `[0,31]`, and `movprfx` hazards for vector-addressed forms. This is one of the richest parser-spec files in the set and effectively documents all visible addressing modes for byte stores.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1b-sve-only.s`
Positive `st1b` coverage for forms illegal in streaming mode; `RUN` expects success only under `+sve`, not bare or `+sme`, and exercises scalar+vector addressing (`uxtw/sxtw`, with or without explicit shift) plus vector-base addressing forms. Integration role is feature-gate separation between SVE and SME for a subset of addressing modes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1b.s`
Main positive `st1b` test; it covers scalar-base forms across `.b/.h/.s/.d`, explicit vector-list spellings, `mul vl` addressing, and scalar+scalar register-offset addressing. It integrates as the core byte-store encoding/disassembly matrix, while the SVE-only file handles streaming-incompatible variants.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1d-diagnostics.s`
Extensive negative test for `st1d`; it checks `mul vl` immediate bounds, restricted predicate rules, vector-list syntax, required scalar register shift `lsl #3`, scalar+vector addressing restrictions including explicit shift requirements, vector-base addressing width and index-multiple constraints, and `movprfx` hazards. Study note: compared with `st1b`, the dominant extra rule is element-size-scaled addressing (`#3` shift, multiples of 8, range `[0,248]`).

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1d-sve-only.s`
Positive SVE-only coverage for `st1d` forms not legal in streaming mode; it focuses on scalar+vector addressing with `uxtw/sxtw/lsl #3` and vector-base addressing. Integration role is identical to `st1b-sve-only.s`: feature-gate separation for streaming mode.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1d.s`
Main positive `st1d` test; it covers scalar-base, `mul vl`, and scalar+scalar `lsl #3` addressing for `.d` stores, with standard feature-gate and unknown-disassembly checks. It serves as the core encoding lock for 64-bit element stores, while diagnostics and SVE-only files carry most of the syntax edge cases.
