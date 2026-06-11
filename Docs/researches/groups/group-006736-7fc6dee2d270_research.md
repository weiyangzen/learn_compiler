## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecb-diagnostics.s`
Negative MC test for `uqdecb` parser/diagnostic behavior under `-mattr=+sve`. It exercises invalid result registers, illegal extra register operands, bad `mul` immediates, and invalid predicate-pattern spellings; it depends on exact `llvm-mc` error text and line coupling, so wording churn or relaxed validation will break it.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecb.s`
Positive encode/decode test for scalar `uqdecb` in 32-bit and 64-bit forms plus aliases like omitted `all`/`mul #1`. The RUN matrix checks assembly with `+sve` and `+sme`, feature-disabled rejection, objdump round-tripping, and `<unknown>` disassembly without SVE; study notes are the pattern/immediate space (`pow2`, `vl*`, `#14..#28`) and how it flips encoding bytes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecd-diagnostics.s`
Negative coverage for `uqdecd`, extending scalar checks with vector-form restrictions and MOVPRFX hazards. Important cases are invalid element width on `z0.s`, bad predicate patterns/immediates, and “unpredictable after predicated movprfx”; this ties parser validation to post-parse hazard diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecd.s`
Positive test for `uqdecd` scalar (`x0`/`w0`) and vector (`z0.d`) forms, including aliases and MOVPRFX-compatible sequences. Dependencies are the SVE/SME feature gates, encoder/decoder, and MOVPRFX compatibility logic; study the separate encodings for scalar vs vector destinations and shared pattern/immediate space.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdech-diagnostics.s`
Diagnostics for `uqdech`, mirroring `uqdecd` but for halfword vector form `z?.h`. It validates element-width enforcement, predicate-pattern checks, immediate range `[1,16]`, and predicated-MOVPRFX unpredictability messages; risk is high duplication with width-specific only differences.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdech.s`
Encoding/disassembly test for `uqdech` across scalar and `z0.h` vector destinations. It verifies alias collapsing, full pattern coverage, feature gating, unknown disassembly without SVE, and safe unpredicated MOVPRFX pairing; study the byte deltas versus `uqdecb/uqdecd/uqdecw`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecp-diagnostics.s`
Focused negative test for `uqdecp` predicate-width validation and MOVPRFX hazard reporting. The key symbol is predicate element suffix acceptance (`p?.h/s/d` but not `b/q` for the shown vector form); this integrates parser register-class checks with the generic MOVPRFX safety pass.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecp.s`
Positive MC test for `uqdecp` on scalar destinations and vector destinations with predicate operands. It checks accepted predicate widths, implicit predicate suffix inference (`p0` canonicalized to `p0.h/s/d` depending on destination), feature gating, and MOVPRFX compatibility; study the difference between scalar `x0/wzr` and vector `z0.{h,s,d}` encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecw-diagnostics.s`
Negative test for `uqdecw`, covering invalid scalar/vector destinations, extra operands, bad `mul` immediates, invalid pattern operands, and predicated-MOVPRFX hazards. It depends on exact diagnostic categories like `invalid element width` vs `invalid operand`, which makes it useful for parser regression detection.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecw.s`
Positive test for `uqdecw` scalar and `z0.s` vector forms with aliases, full predicate-pattern space, and MOVPRFX-safe usage. The RUN lines verify assembly, encoding, round-trip disassembly, and disabled-feature `<unknown>` behavior; study notes are the width-specific opcode-field changes relative to the other `uqdec*` files.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincb-diagnostics.s`
Negative parser test for `uqincb`, the increment counterpart of `uqdecb`. It exercises the same register-form, immediate-range, and pattern validation paths without MOVPRFX cases, so its integration role is mostly parser/diagnostic coverage rather than hazard analysis.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincb.s`
Positive encoding/disassembly test for scalar `uqincb` in `x0`/`w0` forms with aliases and full pattern enumeration. Dependencies are identical to other scalar SVE MC tests; study the opcode-family shift from `uqdecb` to `uqincb` while keeping the pattern/immediate field layout.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincd-diagnostics.s`
Diagnostics for `uqincd` covering scalar/vector result constraints, bad predicate patterns, immediate range enforcement, and predicated-MOVPRFX unpredictability. The visible logic couples element-width checking (`z0.s` rejected) with the generic SVE post-parse movprfx validator.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincd.s`
Positive MC test for `uqincd` on scalar and `z0.d` vector forms, with aliases, all patterns, and MOVPRFX-safe examples. It verifies encoder/decoder symmetry plus feature gating for `+sve` and `+sme`; study the clear split between scalar and vector encodings within one mnemonic family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqinch-diagnostics.s`
Negative coverage for `uqinch`, validating halfword vector destinations, scalar-only operand count for non-vector forms, bad immediates, pattern validation, and predicated-MOVPRFX rejection. Risks are duplicated logic and brittle error-text matching, but that is exactly what the file guards.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqinch.s`
Positive test for `uqinch` scalar and `z0.h` vector encodings, aliases, full pattern set, and MOVPRFX compatibility. Important symbols are `pow2`, `vl*`, and literal patterns `#14..#28`; study it as another width-specialized member of the `uqinc*` family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincp-diagnostics.s`
Negative test for `uqincp` focusing on result-register class errors, invalid predicate operand forms, illegal extra operands, and predicated-MOVPRFX hazards. It is a good reference for predicate register syntax rules (`p0.b/h/s/d` accepted in context, plain `p0`, `/z`, `/m`, or `.q` rejected where not allowed).

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincp.s`
Positive encode/decode test for `uqincp` on scalar and vector destinations, including predicate suffix inference and wide-register edge cases like `wzr`/`p15`. Integration-wise it checks parser canonicalization, encoding, feature gating, and objdump output formatting.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincw-diagnostics.s`
Negative diagnostics for `uqincw`, the word-width increment instruction, including element-width errors on `z0.d`, immediate range checks, invalid predicate patterns, and predicated-MOVPRFX hazards. It depends on shared SVE parser tables plus instruction-specific destination-width rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincw.s`
Positive assembly test for `uqincw` scalar and `z0.s` vector forms. The file’s role is to pin alias behavior, full pattern encoding space, disabled-feature handling, and MOVPRFX compatibility; study how its encodings compare with `uqdecw`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqsub-diagnostics.s`
Negative test for saturating unsigned subtract over vectors, covering register existence, kind/width mismatches, immediate encoding rules (byte immediates vs shifted 8-bit forms), and MOVPRFX unpredictability. It depends on both vector-register parser rules and immediate-shape validation that varies by element width.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqsub.s`
Positive test for `uqsub` register-register and immediate forms across `.b/.h/.s/.d`. The RUN matrix checks canonical printing of shifted immediates (`#255, lsl #8` -> `#65280`), feature gating, and a safe MOVPRFX pair; study the immediate encoding model and aliasing of shifted constants.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uunpkhi-diagnostics.s`
Negative test for `uunpkhi` width legality and MOVPRFX hazards. It enforces the unpack-high widening chain (`b->h`, `h->s`, `s->d`) and uses exact unpredictability diagnostics after both predicated and unpredicated `movprfx`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uunpkhi.s`
Positive encoding/disassembly test for the widening unpack-high instruction. It is minimal but pins all legal widening stages and feature-disabled behavior; study how the high-half variant differs from `uunpklo` only by opcode bits.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uunpklo-diagnostics.s`
Negative counterpart for `uunpklo`, again validating only legal widening pairs and MOVPRFX incompatibility. Integration role is narrow but useful: it protects parser width tables and movprfx hazard classification for a unary widening op.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uunpklo.s`
Positive MC test for unpack-low widening forms. Dependencies are the SVE encoder/decoder and canonical disassembly printer; study notes are the tight one-to-one mapping of mnemonic/width pair to encoding.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uxtb.s`
Positive test for predicated zero-extend-byte instructions to `.h/.s/.d` destinations. It verifies merge-predicate syntax (`p?/m`), multiple destination sizes, and legal use after both predicated and unpredicated `movprfx`; useful for studying predicated unary data-processing encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uxth.s`
Positive test for predicated zero-extend-halfword into `.s/.d` destinations. It covers the same assembler/objdump/feature-gating matrix as `uxtb`, with study value in the width-dependent opcode field and shared MOVPRFX behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uxtw.s`
Positive test for predicated zero-extend-word into `.d` destinations only. It is the narrowest member of the `uxt*` family, so its main role is locking down the single legal width combination and MOVPRFX-safe form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uzp1-diagnostics.s`
Negative diagnostics for `uzp1` on both data and predicate registers. It checks kind/width mismatches, too-few operands, invalid `z32`/`p16`, mixing data and predicate register classes, and MOVPRFX hazards; this is a strong parser regression suite for overloaded mnemonics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uzp1.s`
Positive test for `uzp1` across all data widths and predicate widths. Dependencies are overloaded instruction selection plus encoder/decoder support for both z- and p-register forms; study the separate encodings for data vs predicate unzip.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uzp2-diagnostics.s`
Diagnostics for `uzp2`, mirroring `uzp1` with the same overloaded-parser risks. It ensures operand-count, register-class, width, and MOVPRFX validation stay correct for the second-half variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uzp2.s`
Positive encode/decode test for `uzp2` on vector and predicate registers. It plays the same integration role as `uzp1.s`, but with the alternate opcode; study both together to see predicate/data overloading in the MC layer.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/whilele-diagnostics.s`
Negative test for `whilele` scalar operand typing. It ensures both source scalars are consistently `x` or `w` registers and rejects `sp`/mixed-width combinations, guarding the parser’s tied register-class rules for while-generating predicates.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/whilele.s`
Positive test for `whilele` across `.b/.h/.s/.d` predicate element widths and both 32-bit and 64-bit scalar forms. It mainly locks down scalar-width overloading and encoding differences rather than complicated aliases.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/whilelo-diagnostics.s`
Negative parser coverage for `whilelo`, identical in shape to `whilele-diagnostics.s` but for the strict-less-than variant. Integration role is operand-typing regression coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/whilelo.s`
Positive encoding/disassembly test for `whilelo` with `x` and `w` source pairs over all predicate sizes. Study the opcode-byte differences against `whilele/whilels/whilelt`; otherwise the structure is straightforward.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/whilels-diagnostics.s`
Negative scalar-operand validation for `whilels`. It is another small but useful check that `sp` and mixed `x`/`w` sources are rejected for while-predicate constructors.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/whilels.s`
Positive test for `whilels` across all predicate element sizes and scalar widths. Dependencies are plain MC encode/decode and feature gating; study it as the inclusive signed/unsigned flavor variant pinned by opcode bits.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/whilelt-diagnostics.s`
Negative test for `whilelt` operand typing, rejecting `sp` and mixed `x`/`w` sources. It is minimal but important because these while instructions share parsing machinery and can regress together.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/whilelt.s`
Positive MC test for `whilelt` on `.b/.h/.s/.d` predicates with both scalar widths. The file’s main study value is the consistent syntax plus distinct encodings across the `whilel*` family.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/wrffr-diagnostics.s`
Negative diagnostics for `wrffr`, specifically proving only `p?.b` is legal. This depends on predicate register element-suffix validation and exact `invalid predicate register` wording.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/wrffr.s`
Positive test for `wrffr p?.b`, with a notable gating distinction: it requires `sve` but not `sme`. Its integration role is feature-gate specificity plus encoding/unknown-disassembly coverage for a stateful SVE flag-register instruction.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/zip1-diagnostics.s`
Negative test for overloaded `zip1` on vectors and predicates, checking kind/width mismatches, missing operands, invalid register numbers, mixed register classes, and MOVPRFX hazards. The risk profile is the same as `uzp*`: parser overload ambiguity and exact diagnostic wording.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/zip1.s`
Positive encode/decode test for `zip1` on both z- and p-register forms across all widths. It validates feature gating, canonical instruction printing, and distinct data-vs-predicate encodings for the same mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/zip2-diagnostics.s`
Negative diagnostics for `zip2`, structurally matching `zip1-diagnostics.s`. It exists to pin the alternate unzip/zip opcode’s parser behavior rather than new syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/zip2.s`
Positive MC test for `zip2` on vectors and predicates. Study it together with `zip1.s` to see how only opcode fields change while syntax, feature requirements, and overloaded parsing remain the same.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/adclb-diagnostics.s`
Negative SVE2 test for `adclb`, enforcing legal element widths (`.s` and `.d` only in the visible file) and predicated-MOVPRFX hazards. It depends on SVE2 feature gating and the shared movprfx post-check.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/adclb.s`
Positive encode/decode test for `adclb` with `.s` and `.d` forms, assembled under `+sve2` or `+sme`. Integration role is SVE2 arithmetic coverage plus proof that unpredicated `movprfx` can precede it safely.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/adclt-diagnostics.s`
Negative counterpart for `adclt`, checking the same width restrictions and predicated-MOVPRFX rejection. It guards the parser tables for the top-half carry-add mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/adclt.s`
Positive test for `adclt` in `.s` and `.d` forms, with feature-disabled `<unknown>` expectations and MOVPRFX-safe sequencing. Study notes are mainly the opcode delta from `adclb`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/addhnb-diagnostics.s`
Negative diagnostics for `addhnb`, which narrows the high half of widened additions. It rejects all same-width operand spellings, proving operands must be one width larger than the destination, and also checks MOVPRFX incompatibility.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/addhnb.s`
Positive test for legal narrowing pairs `h->b`, `s->h`, and `d->s`. The file ties together SVE2 feature gating, encoding, and the widen-then-narrow operand relationship central to the mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/addhnt-diagnostics.s`
Negative parser test for `addhnt`, mirroring `addhnb` but for the top half. It mainly protects operand-width rules and movprfx hazard diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/addhnt.s`
Positive encode/decode coverage for `addhnt`’s legal narrowing pairs. Study it against `addhnb.s`; syntax is identical while the opcode selects low vs high result half.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/addp-diagnostics.s`
Negative diagnostics for predicated pairwise `addp`, emphasizing tied destination/source register requirements, element-width consistency, and restricted merge-predicate rules (`p0..p7`, `/m` only). It depends on both operand-tie checking and predicate-mode validation.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/addp.s`
Positive MC test for predicated `addp` across `.b/.h/.s/.d`, including MOVPRFX compatibility. The important visible symbols are the tied first source/destination register and restricted predicate usage; study how the printer preserves that exact form.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/aesd-diagnostics.s`
Negative diagnostics for SVE AES decrypt round `aesd`, requiring destination/source 1 register equality, `.b` element width only, and no preceding MOVPRFX. It specifically tests `+sve2-aes`, so it also exercises extension-specific parser tables.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/aesd.s`
Positive encoding test for `aesd z?.b, z?.b, z?.b` under `+sve2-aes`, `+sve2,+sve-aes`, and `+ssve-aes,+sve-aes`. It is mainly a feature-gating matrix test: same instruction accepted under multiple extension spellings and rejected under plain `+sme`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/aese-diagnostics.s`
Negative diagnostics for AES encrypt round `aese`, parallel to `aesd-diagnostics.s`. It enforces tied destination/source, byte-only width, and MOVPRFX incompatibility.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/aese.s`
Positive MC test for `aese` with the same multi-extension acceptance matrix as `aesd.s`. Its integration role is extension aliasing and exact error messaging for missing `sve-aes`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/aesimc-diagnostics.s`
Negative test for AES inverse mix-columns `aesimc`, a unary tied-register instruction. It guards tied-operands, byte-only width, and MOVPRFX incompatibility.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/aesimc.s`
Positive test for `aesimc` on `z0.b` and `z31.b`, again across the `sve2-aes`/`sve-aes` feature matrix. Study it as a compact example of extension-gated unary vector instructions in MC tests.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/aesmc-diagnostics.s`
Negative diagnostics for AES mix-columns `aesmc`, structurally identical to `aesimc-diagnostics.s`. It protects the same tied-register, width, and MOVPRFX rules for the sibling opcode.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/aesmc.s`
Positive encoding/disassembly test for `aesmc` on byte vectors. The key integration concern is feature gating: accepted with AES SVE extensions, rejected with plain `+sme`, and shown as `<unknown>` when `sve-aes` is absent in objdump.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bcax-diagnostics.s`
Negative test for `bcax`, covering width mismatches, tied destination/source-1 requirement, and predicated-MOVPRFX hazard diagnostics. Since visible aliases collapse all widths to `.d` semantics, parser width handling is a central risk area.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bcax.s`
Positive test for `bcax` plus its `.b/.h/.s` aliases printing canonically as `.d`. It verifies alias normalization, encoding stability, feature gating, and MOVPRFX-safe use; study this as a good example of architectural alias compression in disassembly.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bdep-diagnostics.s`
Negative diagnostics for bit-permute `bdep`, checking element-width consistency and MOVPRFX incompatibility. The visible feature set is `+sve2,+sve-bitperm`, so the file also couples instruction parsing to optional bitperm extension gating.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bdep.s`
Positive MC test for `bdep` across `.b/.h/.s/.d` and under both `+sve2,+sve-bitperm` and `+ssve-bitperm`. Its main role is extension-feature validation plus width-specific encoding coverage for bit permutation instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bext-diagnostics.s`
Negative counterpart for `bext`, again checking element-width agreement and MOVPRFX rejection. It shares the same extension dependency and parser surface as `bdep`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bext.s`
Positive encoding/disassembly test for `bext` over all element sizes under bitperm-enabled configurations. Study it with `bdep.s` and `bgrp.s` as a cluster of extension-gated bit-manipulation opcodes.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bfscale-diagnostics.s`
Negative test for `bfscale`, focusing on half-precision-only operand widths, restricted predicates `p0..p7/m`, tied destination/source register, and rejection of zeroing predicates. It exercises a less common extension flag, `+sve-bfscale`, and thus is valuable feature-gating coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bfscale.s`
Positive test for `bfscale z?.h, p?/m, z?.h, z?.h`, including disassemble/reassemble round-tripping and legal MOVPRFX pairing. Important configuration is `+sve,+sve-bfscale` rather than generic SVE2; study this file for extension-specific predicated arithmetic syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bgrp-diagnostics.s`
Negative diagnostics for `bgrp`, another bitperm instruction, checking width consistency and MOVPRFX incompatibility. It is small but important because feature-gated instruction families often share parser tables and regress together.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bgrp.s`
Positive encode/decode test for `bgrp` across all element widths and both `sve-bitperm` feature spellings. Integration role is the same as `bdep/bext`: pin feature gating, encoding, and `<unknown>` fallback without the extension.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bsl-diagnostics.s`
Negative diagnostics for four-operand `bsl`, covering width mismatches, tied destination/source-1 rule, and predicated-MOVPRFX hazards. It relies on the parser enforcing the unusual operand tie in addition to width uniformity.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bsl.s`
Positive test for `bsl` in canonical `.d` form plus a MOVPRFX-safe example. The file is intentionally minimal because aliases and shared semantics are covered elsewhere; it mainly locks down opcode bits and tie semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bsl1n-diagnostics.s`
Negative diagnostics for `bsl1n`, identical in structure to `bsl-diagnostics.s` but for the “first source negated” variant. It protects operand tying, width checks, and movprfx hazard handling.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bsl1n.s`
Positive MC test for `bsl1n` plus MOVPRFX compatibility. Study it with `bsl.s` and `bsl2n.s`; the syntax stays constant while opcode bits capture the Boolean variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bsl2n-diagnostics.s`
Negative diagnostics for `bsl2n`, again validating width uniformity, destination/source tie, and predicated-MOVPRFX rejection. The redundancy is intentional to catch per-mnemonic table drift.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bsl2n.s`
Positive encoding test for `bsl2n` with a MOVPRFX-safe sequence. Its role is narrow but important: confirm the third Boolean select variant maps to the expected opcode and feature requirement.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/cadd-diagnostics.s`
Negative diagnostics for complex add `cadd`, checking tied destination/source-1 and allowed rotations only (`90` or `270`). It also verifies predicated-MOVPRFX unpredictability, so it touches both immediate-domain validation and hazard logic.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/cadd.s`
Positive MC test for `cadd` across all element widths and both legal rotations. Study notes are the rotation-immediate field and the tied source/destination requirement; integration-wise it is a standard SVE2 encode/decode/feature-gating matrix.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/cdot-diagnostics.s`
Comprehensive negative test for complex dot-product forms, covering valid accumulator/input width pairs, restricted indexed-vector register ranges, lane-index bounds, rotation domain (`0/90/180/270`), and MOVPRFX hazards for both plain and indexed forms. This is one of the richer parser tests in the set because it combines width, lane, rotation, and register-class constraints.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/cdot.s`
Positive test for `cdot` in full-vector and indexed-lane forms, including rotations and multiple legal lane encodings. It depends on SVE2 encoder/decoder support for both full and indexed vector operands; study the indexed restricted-register encoding (`z0..z7` or `z0..z15` depending on width) and rotation field mapping.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/cmla-diagnostics.s`
Negative diagnostics for complex multiply-accumulate, checking valid width pairings, restricted indexed-vector registers, lane bounds, rotation domain, and predicated-MOVPRFX hazards. Like `cdot-diagnostics.s`, it is a dense parser/validator regression test rather than a simple opcode check.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/cmla.s`
Positive coverage for `cmla` in full-vector and indexed forms across `.b/.h/.s/.d`, with multiple rotations and MOVPRFX-safe examples. Important symbols are the rotation immediates and indexed lane spellings; this file is a strong reference for complex-number SVE2 syntax and encoding diversity.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/directive-arch-negative.s`
Negative test for `.arch` feature toggling, proving that `+no...` modifiers disable previously enabled SVE2/SVE extension subsets. It integrates assembler directive parsing with feature-gated instruction acceptance; the main study point is that compound extensions like `sve2-aes` still boil down to lower-level requirements such as `sve-aes`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/directive-arch.s`
Positive `.arch` directive test showing feature enablement by architecture string. It verifies that individual SVE2-related extensions (`sve2-aes`, `sve2-sm4`, `ssve-bitperm`, `sve-bfscale`, etc.) are sufficient for their instructions and that directive parsing feeds the same MC feature gates as `-mattr`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/directive-arch_extension-negative.s`
Negative test for `.arch_extension` toggling with `no...` forms. Its role mirrors `directive-arch-negative.s`, but at the extension-directive layer; study it to see how assembler-local feature state can be incrementally enabled and disabled.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/directive-arch_extension.s`
Positive `.arch_extension` test covering SVE2 and related subextensions. It ensures extension directives alone are enough to authorize the shown instructions and that the parser maps symbolic extension names to the expected feature bits.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/directive-cpu-negative.s`
Negative `.cpu` feature-modifier test, combining base CPU `generic` with extension on/off toggles. It is notable for subtle requirement messages such as `sve or ssve-aes sve-aes` or `sve or sme2p1 sve-sha3`, so it guards both feature-state handling and user-facing diagnostics.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/directive-cpu.s`
Positive `.cpu` directive test showing `generic+...` modifiers enabling the same SVE2/SVE subextensions covered by the other directive files. Integration-wise it confirms that CPU modifiers, `.arch`, `.arch_extension`, and `-mattr` all converge on the same instruction-availability checks.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/eor3-diagnostics.s`
Negative diagnostics for three-input exclusive-or `eor3`, checking width consistency, tied destination/source-1, and predicated-MOVPRFX incompatibility. Because visible aliases collapse to `.d` behavior, width validation is especially important here.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/eor3.s`
Positive test for `eor3` plus its `.b/.h/.s` aliases printing canonically as `.d`. It verifies alias normalization, encoding, feature gating, and safe unpredicated MOVPRFX sequencing; this is the bitwise sibling of `bcax.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/eorbt-diagnostics.s`
Negative parser test for `eorbt`, limited here to width consistency and predicated-MOVPRFX hazard reporting. Even though the visible slice is small, it still shows the integration pattern used throughout SVE2 diagnostics: feature-enabled assembly plus exact error-string checks for parser and MOVPRFX safety logic.
