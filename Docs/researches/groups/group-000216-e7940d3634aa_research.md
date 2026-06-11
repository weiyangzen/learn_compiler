## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-3.s`
Positive GAS acceptance test for SME2 64-bit tuple memory ops: `ld1d`, `ldnt1d`, `st1d`, and `stnt1d`. It stresses contiguous and strided `z` groups of size 2 and 4, predicate-as-counter operands `pn8..pn15`, base+`mul vl` immediates, and register-offset forms with `lsl #3`; integration-wise this exercises operand parsing and encoding selection for SME2 load/store families. Study note: the value is in boundary shapes and addressing modes, not runtime semantics; repetition helps detect off-by-one mistakes in tuple alignment and offset-range checks.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-30-invalid.s`
Negative test for SME2 `uzp` tuple forms. It deliberately breaks destination tuple size/alignment, mixed element widths, malformed aggregate syntax, and invalid contiguous/strided ranges so GAS should reject the source. Study note: this file documents the structural invariants for `uzp` better than prose would, especially the legal pair/quad register grouping rules.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-30.s`
Positive test for SME2 tuple `uzp` and `zip` instructions across `.b/.h/.s/.d/.q`. Important symbols are the pair and quad tuple spellings (`{ z0.b - z1.b }`, `{ z0.b - z3.b }`) plus edge register numbers near `z31`; integration role is validation of parser acceptance and correct encoding choice for the new tuple variants. Risk/study: because only legal forms appear, it complements `sme2-30-invalid.s` to pin down width consistency and tuple-start alignment.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-4-invalid.s`
Negative test for SME2/SVE2.1-style `ld1h` tuple loads. It probes bad tuple shapes, wrong predicate class (`p8`, `/m`, missing `/z`), forbidden registers (`xzr`, `sp,sp`), wrong shift amounts, and invalid strided tuple patterns like `{ z0.h, z3.h }`; this guards assembler operand validation for halfword tuple loads. Study note: the invalid cases show the exact contract for register-offset addressing: 64-bit GPRs only and `lsl #1` only.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-4-sve2p1.s`
Positive SVE2.1-flavored acceptance test for `ld1h`/`ldnt1h`/`st1h`/`stnt1h` in tuple forms. Coverage centers on pair and quad contiguous tuples, `pn` predicates, base+`mul vl` immediates, and register-offset forms with `lsl #1`; the filename indicates this variant is expected under `+sve2p1` rather than full SME2. Study note: compare with `sme2-4.s` to see the same syntax accepted under two architecture feature paths.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-4.s`
Main positive SME2 test for 16-bit tuple memory ops. It expands coverage beyond the SVE2.1 subset by including strided tuples like `{ z0.h, z8.h }` and `{ z0.h, z4.h, z8.h, z12.h }` for all four memory mnemonics, plus case-insensitive spellings and edge offsets; this feeds the SME2 tuple load/store encoder and parser. Risk/study: the dense repetition hides the key rules: legal tuple stride patterns, `pn8..pn15` usage, and `lsl #1` for register offsets.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-5-invalid.s`
Negative test for 32-bit tuple `ld1w` loads. It mirrors the `ld1h` invalid matrix with wrong tuple shapes, bad predicate namespace, illegal GPR forms, incorrect `lsl` value, and malformed strided tuples, ensuring operand diagnostics stay architecture-accurate. Study note: use it to infer the accepted tuple templates and that register-offset addressing is fixed to `lsl #2`.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-5-sve2p1.s`
Positive SVE2.1 acceptance test for tuple `ld1w`/`ldnt1w`/`st1w`/`stnt1w`. It covers pair and quad contiguous tuple groups, immediate `mul vl` addressing, and register-offset addressing with `lsl #2`; this is the feature-gated sibling of the broader SME2 test. Risk/study: there are no strided tuple loads/stores here, so the file mostly validates the common SVE2.1 parser surface.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-5.s`
Full SME2 positive test for 32-bit tuple memory instructions. Important coverage includes contiguous and strided tuple groups, non-temporal variants, `pn` predicates, edge register tuples around `z31`, and register-offset forms using `lsl #2`; integration-wise it exercises the assembler’s SME2 tuple-memory encoding tables. Study note: the interesting difference from the SVE2.1 version is the extra strided tuple syntax.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-6-invalid.s`
Negative test for several SME2 control/data-movement instructions: `cntp`, `pext`, `ptrue`, and `sel`. It intentionally uses bad register classes, out-of-range `pn` indices, wrong element qualifiers, malformed tuple destinations, and illegal predicate slice indices to verify diagnostics across multiple parser paths. Study note: this file is especially useful for learning the split between normal predicates `pN` and tuple predicates `pnN`.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-6-sve2p1.s`
Positive SVE2.1 acceptance test for `cntp`, `pext`, and `ptrue`. Important symbols are tuple predicates `pn0..pn15`, lane indices like `pn8[3]`, and grouped predicate destinations such as `{ p0.b - p1.b }`; integration role is feature-gated validation of parser and encoder support for these predicate-manipulation instructions. Study note: only the SVE2.1-safe subset is present here; `sel` appears only in the SME2 file.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-6.s`
Positive SME2 test for `cntp`, `pext`, `ptrue`, and tuple `sel`. It validates element-size variants, grouped predicate extraction, and `sel` on pair and quad vector tuples under tuple predicates `pn8..pn15`; this broadens the SVE2.1 predicate tests with SME2 tuple data selection semantics. Risk/study: the `sel` cases encode strict coupling between predicate width and tuple layout, so they are good references for register-group legality.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-7-invalid.s`
Negative test for `whilege` tuple-predicate generation. It injects wrong destination classes, invalid predicate numbers, non-`x` registers, missing `vlxN` multipliers, and bad immediate spellings so GAS should reject every line. Study note: the file makes clear that these forms require `pn8..pn15`, 64-bit scalar operands, and a literal `vlx2`/`vlx4`.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-7.s`
Positive test for SME2 tuple-predicate `while*` instructions: `whilege`, `whilegt`, `whilehi`, `whilehs`, `whilele`, `whilelt`, `whilelo`, and `whilels`. It spans `.b/.h/.s/.d`, both `vlx2` and `vlx4`, and edge GPR operands like `xzr` and `x30`; integration-wise this exercises comparison-family encoding and predicate-destination validation. Study note: because each condition code repeats the same operand matrix, differences are about mnemonic decoding rather than syntax.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-8-invalid.s`
Negative test for SME2 tile/vector transfer and table-lookup instructions: `zero`, `movt`, `ldr`, `luti2`, and `luti4`. It checks malformed `zt0` syntax, illegal indices, wrong register classes, unsupported element widths, bad tuple layouts, and misuse of the special table register; this protects several independent parser branches. Study note: `zt0` is treated as a special architectural object with far tighter syntax than normal `z` registers.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-8.s`
Positive test for `zero { zt0 }`, `movt` transfers between `x` registers and `zt0` slots, `ldr`/`str` of `zt0`, and `luti2`/`luti4` table lookups. Important coverage includes valid slot indices, tuple forms over `.b/.h/.s`, and edge register groups near `z31`; this file exercises the SME2 table-register surface and corresponding encoders. Risk/study: the lookup tests show that legal source lane ranges depend on tuple width and whether the operation is `luti2` or `luti4`.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-9-invalid.s`
Negative test for SME2 ZA accumulation instructions (`add`, `sub`, `fadd` families) in both ZA-array and tuple-vector forms. It attacks row selector ranges (`w7`, `w12`, bad column/range syntax), illegal `vgx` modifiers, mismatched tuple widths, wrong element types, and malformed destructive tuple ALU operands. Study note: the file doubles as a compact spec for ZA slice indexing and tuple alignment rules.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-9.s`
Positive test for integer/FP tuple accumulation into `za.s`, plus tuple-vector `add`/`sub` forms outside ZA. Key symbols are ZA slice selectors like `za.s[w8, 0, vgx2]`, pair/quad tuple groups, and destructive forms with scalar or tuple third operands; integration-wise this covers the SME2 ZA tile-accumulation parser/encoder. Risk/study: the valid wraparound tuple spellings such as `{ z31.s - z0.s }` are easy to miss but architecturally important.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-f64f64-1-invalid.s`
Negative test for double-precision ZA tuple reducers `fadd`/`fsub` into `za.d`. It validates rejection of bad row selectors, illegal tuple starts and sizes, wrong `vgx` modifiers, and incorrect element widths. Study note: unlike the `s`-element ZA tests, this file narrows the legal domain to `.d` tuples and `vgx2`/`vgx4` patterns consistent with 64-bit accumulation.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-f64f64-1.s`
Positive acceptance test for `fadd` and `fsub` into `za.d` from pair and quad `.d` tuples. It covers `vgx2`/`vgx4`, boundary row/column selectors, and edge register groups near `z31`; integration role is the floating-point counterpart to the integer ZA reduction tests. Study note: the file is concise because only the tuple-to-ZA forms are relevant here, without extra scalar or tuple-3rd-operand variants.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-f64f64-2-invalid.s`
Negative test for double-precision `fmla` into `za.d`. It rejects bad ZA selectors, invalid tuple sizes, illegal lane indices like `z0.d[2]`, wrong `vgx` modifiers, and malformed tuple/tuple fused forms. Study note: the lane-index failures reveal the scalar-lane forms only admit the architecturally defined sublane range for `.d`.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-f64f64-2.s`
Positive test for `fmla` and `fmls` into `za.d` using scalar-lane, whole-vector, and tuple-vs-tuple multiplicands. Important coverage includes pair and quad tuple groups, `vgx2`/`vgx4`, wrapped register ranges like `{ z31.d - z0.d }`, and lane operands `zN.d[0|1]`; this drives encoder selection across all legal form families. Study note: the file is a good map of destructive vs non-destructive tuple fused-multiply syntax in SME2.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-faminmax-illegal.s`
Pure negative/illegal test for `famax` and `famin` tuple forms. It categorizes failures by operand mismatch, disallowed types, malformed ranges, spelling/qualifier errors, out-of-range registers, and illegal `movprfx` prefixing; integration-wise it likely pairs with expected diagnostics to lock down both parser and post-parse legality checks. Study note: the `movprfx` cases show these instructions are subject to extra composability restrictions, not just raw syntax checks.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-faminmax.s`
Positive test for tuple `famax` and `famin` over `.h/.s/.d` pair and quad groups, plus explicit `.inst` encodings that should decode as invalid because `sz==00`. This file exercises both assembler acceptance and disassembler/decoder edge handling for SME2 floating-point extrema tuple instructions. Study note: the inserted `.inst` lines are important ABI/tooling coverage because they test decode legality independent of parser syntax.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-fp8-fail.s`
Macro-driven negative test suite for SME2 FP8 conversion and `fscale` instructions. Macros `cvt_pat1`, `cvt_pat2`, `cvt_pat3`, `fscale_single`, and `fscale_multi` systematically vary source/destination widths, tuple alignment, and group tying so the assembler should reject the malformed variants. Study note: this file is especially valuable because the macros expose the conceptual rules behind FP8 tuple conversions without needing many separate files.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-fp8.s`
Positive macro-driven acceptance test for SME2 FP8 conversions (`bf1cvt`, `bf2cvt`, `f1cvt`, `fcvtn`, `bfcvt`, `fcvt`, etc.) and `fscale`. The macros encode valid pair/quad tuple starts, legal FP8/BF16/F16/F32 width relationships, and both scalar-vector and tuple-vector exponent scaling; integration role is broad parser/encoder coverage for the FP8 SME2 extension. Study note: the comments explain the semantic grouping better than most tests, especially how FPMR scaling modes map onto instruction families.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-i16i64-1-invalid.s`
Negative test for integer accumulation into `za.d` from `.d` tuples, including plain `add` and tuple/scalar or tuple/tuple variants. It rejects bad ZA selectors, tuple starts, mixed widths, malformed `vgx` modifiers, and wrong scalar register classes, protecting the signed/unsigned 16-to-64 accumulation syntax. Study note: the illegal cross-width cases (`za.s` with `.d` tuples, `.s` tuples with `.d` ZA) are the key type-safety checks.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-i16i64-1.s`
Positive acceptance test for integer `add` into `za.d` from pair and quad `.d` tuples, with scalar and tuple third operands. Important symbols are `za.d[w8, 0, vgx2|vgx4]`, wrapped tuple ranges around `z31`, and destructive tuple ALU forms; integration-wise it validates integer SME2 accumulation encoding on 64-bit ZA elements. Study note: the valid wraparound tuple syntax is intentionally mirrored between ZA and non-ZA forms.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-i16i64-2-invalid.s`
Negative test for widening multiply-accumulate families like `smlall` plus deliberate misspellings such as `sumlall`. It attacks ZA slice ranges (`0:3` only), bad `vgx` modifiers, wrong source widths, illegal lane indices, malformed tuple starts, and unsupported mnemonic spellings, ensuring the widening integer multiply parser does not over-accept. Study note: the file encodes several hidden invariants at once: allowed ZA segment width, tuple multiplicity, and lane index bounds.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-i16i64-2.s`
Positive test for `smlall`, `smlsll`, `umlall`, and `umlsll` into `za.d` from `.h` operands. It covers scalar-lane, whole-vector, tuple+vector, and tuple+tuple forms over pair and quad groups, with valid lane indices and wrapped tuple ranges; this exercises a large part of the widening integer multiply-accumulate encoder surface. Study note: compare signed vs unsigned mnemonic families here; the syntax is parallel, so only opcode selection should vary.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-i16i64-3-invalid.s`
Negative test for `.h`-based dot-product accumulation into `za.d`, mostly around `sdot` plus obviously unsupported `sudot` spellings/forms. It checks illegal lane indices and rejects non-existent signed/unsigned hybrid mnemonics in this encoding space. Study note: small file, but useful because it isolates lane-index legality from the broader tuple-shape checks handled elsewhere.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-i16i64-3.s`
Positive test for `sdot` and `udot` into `za.d` using pair and quad `.h` tuples, scalar-lane sources, whole-vector sources, and tuple-vs-tuple forms. Coverage includes `vgx2`/`vgx4`, wrapped ranges around `z31`, and lane indices `0`/`1`; integration role is validating the 16-bit dot-product SME2 encodings. Study note: the allowed lane range is small because each `.h` source contributes packed subelements to the dot product.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-i16i64-4-invalid.s`
Negative test for `svdot`/`uvdot`-style variants, rejecting illegal pair forms, bad lane indices, wrong tuple starts, and unsupported whole-vector or tuple-tuple forms. This keeps the specialized dot-product subset from inheriting acceptance rules from the more general `sdot`/`udot` parser. Study note: the first line is important because it shows `svdot` is quad-only in this test surface.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-i16i64-4.s`
Positive test for `svdot` and `uvdot` into `za.d` from quad `.h` tuples with lane-selected vector sources. Important coverage is `vgx4`, boundary tuple starts, alternate lane indices, and edge tuples near `z31`; this is a narrowly scoped encoder/parser test for the quad-only signed/unsigned vector dot variants. Study note: unlike `sdot`/`udot`, only the quad tuple family appears.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-lutv2-illegal.s`
Negative/illegal test for `movt` and `luti4` on `zt0`. It stresses malformed tuple syntax, bad qualifiers, wrong register kinds, missing `mul vl`, out-of-range indices/registers, stride mistakes, and incorrect operand counts, covering both parser and semantic legality. Study note: the explicit “incorrect stride” block is the clearest statement of legal LUT destination layouts.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-lutv2.s`
Positive test for `movt` writes into `zt0` and `luti4` loads from `zt0` into contiguous or explicitly listed byte tuples. It includes both stride-1 and stride-4 destination spellings plus raw `.inst` words that should decode as invalid because `sz != 00`; integration-wise this hits parser, encoder, and decode-side legality. Study note: the explicitly listed stride-1 tuple is a useful contrast with the contiguous range syntax.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-1.s`
Positive SME2.1 test for `movaz` between ZA tiles (`ZA0V`, `ZA0H`, etc.) and 2- or 4-register vector tuples. It covers vertical and horizontal tile banks, widths `.b/.h/.s/.d`, multiple ZA bank numbers, and legal row/column subranges; this exercises the new SME2.1 tile-to-tuple transfer syntax. Study note: the varying column slices show how tile element width determines the legal subrange size.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-2-bad.s`
Negative SME2.1 test for strided `luti2`/`luti4`. It rejects illegal strided tuple layouts, wrong element widths, missing `zt0`, out-of-range lane indices, bad tuple strides, and malformed source tuple syntax. Study note: these “bad” cases are the best guide to the specific strided-register patterns accepted by the SME2.1 lookup instructions.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-2.s`
Positive SME2.1 test for strided `luti2` and `luti4` in 2-register and 4-register forms over `.b` and `.h`. Important patterns include spaced tuples like `{ z0.b, z8.b }` and `{ z0.b, z4.b, z8.b, z12.b }`, source lane selection from `zN[...]`, and edge tuples near `z31`; integration role is parser/encoder coverage for the SME2.1 strided lookup extension. Study note: lane-index ranges differ between 2-register and 4-register forms, which the file makes visible.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-3-bad.s`
Negative test for SME2.1 `movaz` from ZA arrays to 2-register and 4-register vector groups. It breaks element-width matching, bank/index legality, `vgx2`/`vgx4` use, tuple size/alignment, and even basic operand syntax. Study note: because `movaz` has many near-miss spellings, these cases are important to stop accidental acceptance through loose parsing.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-3.s`
Positive SME2.1 acceptance test for `movaz` from `za.{b,h,s,d}` array slices into 2-register and 4-register vector tuples. It systematically covers valid widths, tuple sizes, row selectors, edge tuple starts, and `vgx2`/`vgx4` modifiers; this is core parser/encoder coverage for the array-to-vector move path. Study note: the file shows that `.d` forms are the most constrained, with only a few legal row/column combinations.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-4-bad.s`
Negative test for SME2.1 single-vector `movaz` from ZA tiles. It combines wrong tile-bank qualifiers (`za0vh`, missing bank suffixes), width mismatches, illegal `w` selectors, out-of-range columns, and malformed operand counts. Study note: the file clarifies that each width maps to a different legal column range and ZA bank namespace.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-4.s`
Positive SME2.1 single-vector `movaz` test from horizontal and vertical ZA tile banks into scalar `zN.{b,h,s,d,q}` vectors. It covers edge `z` registers, several ZA bank numbers (`za0h`, `za15v`, etc.), and width-specific valid column ranges; integration role is validating tile-to-vector encoding and operand checking. Study note: this is the scalar-vector counterpart to the tuple `movaz` tests.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-5-bad.s`
Negative SME2.1 test for `zero` on ZA array slices. It probes bad widths, illegal row selectors, malformed range syntax, unsupported `vgx` multipliers, and invalid span lengths for single-, double-, and quad-vector zeroing. Study note: the invalid range shapes make the allowed ZA slice granularities explicit.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-5.s`
Positive SME2.1 test for `zero` over ZA `d`-element slices. It covers single-vector, double-vector, and quad-vector zeroing with no `vgx`, `vgx2`, and `vgx4`, across multiple legal row and column spans; this is parser/encoder coverage for the ZA slice-clear instruction family. Study note: only `.d` is exercised here, so the test is about slice geometry rather than width polymorphism.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p2.s`
Positive test for SME2.2-style tuple `fmul` over pair and quad groups, in both tuple+scalar and tuple+tuple forms. It spans `.h/.s/.d`, edge registers near `z31`, and symmetric/asymmetric operand placement; integration-wise this exercises new tuple floating-point multiply encodings. Study note: there is no negative companion in the prompt, so this file mainly documents the legal surface by example.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p3-bad.s`
Negative test for SME2.3 additions `luti6` and `sqrshrn`. It rejects malformed source tuple shapes, wrong index grouping, bad lookup-span lengths, illegal table-register usage, and out-of-range narrowing immediates. Study note: `luti6` adds another lookup geometry, and this file shows its stricter source-group requirements versus `luti2/4`.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p3.s`
Positive SME2.3 acceptance test for `luti6` in `zt0`-based byte lookup forms and in halfword tuple forms that take vector-group indices like `{ z0-z1 }[0]`. Important coverage includes contiguous and strided tuple destinations, edge tuples near `z31`, and both scalar and multi-register lookup sources; integration role is parser/encoder validation for the new six-way LUT instruction. Study note: the halfword forms make the source-index group explicit in a way earlier LUT files do not.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ssbs.s`
Assembler feature/configuration test for the `ssbs` system register. The `.ifdef SUCCESS`, `ERROR1`, and `ERROR2` blocks gate positive and negative cases, while `.irp` expands register-number coverage for `msr`/`mrs`; integration-wise this depends on harness-defined symbols and feature flags to test both accepted and rejected assembly. Study note: this is more of a feature-gating/config test than an instruction-surface matrix.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/stshh.s`
Minimal acceptance test for `stshh` with the memory-ordering qualifiers `keep` and `strm`. Its role is simply to ensure the mnemonic parses and the two policy keywords map to distinct encodings. Study note: because the file is tiny, any failure here likely points to mnemonic registration or qualifier parsing rather than operand-shape logic.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-add.s`
Positive SVE immediate test for vector `add`/`sub` across `.b/.h/.s/.d`. It systematically walks immediate boundaries, sign-extension behavior, and optional `lsl #8` forms to validate immediate-range encoding rules for each element width; this is core operand-range coverage for SVE integer ALU immediates. Study note: the halfword section is the richest because it exercises both plain and shifted immediates around wraparound limits.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-aes2.s`
Positive SVE crypto extension test for tuple AES instructions (`aesd`, `aese`, `aesdimc`, `aesemc`) and polynomial multiply (`pmlal`, `pmull`). It stresses pair and quad byte tuples plus `zN.q[M]` lane selection at both low/high boundaries; integration-wise this hits parser and encoder logic for tuple crypto operations. Study note: the labeled blocks `a:`..`j:` make it easier to correlate individual instruction families in expected disassembly output.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16b16-sme2-bad-1.s`
Negative test for SME2 BFloat16 tuple instructions (`bfmax`, `bfmaxnm`, `bfmin`, `bfminnm`, `bfclamp`). It injects width mismatches, malformed tuple bounds, wrong scalar element types, and bad multiple-vector tuple combinations to verify strict typing and grouping rules. Study note: the bad cases show that these SME2 tuple forms are narrower and more constrained than the superficially similar SVE2 scalar-vector BF16 operations.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16b16-sme2.s`
Positive SME2 BFloat16 tuple test for `bfmax`, `bfmaxnm`, `bfmin`, `bfminnm`, and `bfclamp` over pair and quad `.h` groups. It covers tuple+scalar and tuple+tuple forms, edge groups near `z31`, and several nontrivial legal operand combinations; this is the acceptance counterpart to the SME2 BF16 negative test. Study note: `bfclamp` is asymmetric, so compare its operand roles carefully against the max/min families.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16b16-sve2-bad-1.s`
Short negative test for SVE2 BF16 operations, mostly illegal predication/movprfx interactions and bad scalar-lane indices for `bfmla`/`bfmls`. It is a focused sanity check that these mnemonics are not accepted under unsupported forms. Study note: the movprfx-related failures matter because those hazards are easy to miss in pure syntax testing.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16b16-sve2-bad-2.s`
Comprehensive negative test for SVE2 BF16 arithmetic (`bfadd`, `bfmax*`, `bfmin*`, `bfmla`, `bfmls`, `bfmul`, `bfsub`, `bfclamp`). It stresses wrong widths, bad predicate qualifiers, illegal lane indices, tuple syntax where scalar syntax is expected, and problematic `movprfx` compositions. Study note: this file is effectively the operand-typing spec for the SVE2 BF16 instruction family.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16b16-sve2.s`
Positive SVE2 BF16 test suite covering predicated arithmetic, unpredicated arithmetic, clamp, and lane-multiply accumulate/subtract forms. It also includes valid `movprfx` combinations to verify the assembler’s hazard rules for composable BF16 operations; integration role is broad acceptance coverage for the BF16 SVE2 surface. Study note: the file intentionally mirrors the negative matrices, so it is useful to diff with `sve-b16b16-sve2-bad-2.s`.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16mm.s`
Tiny positive test for `bfmmla` matrix multiply-accumulate on BF16 inputs. It checks only register-edge combinations, so its main role is mnemonic registration and operand-class validation for the BF16 matrix extension. Study note: because there is no negative companion here, failures would likely indicate missing instruction support rather than subtle range bugs.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-bfloat-movprfx.s`
Targeted test for `movprfx` interaction with SVE BF16 instructions (`bfdot`, `bfmmla`, `bfmlalb`, `bfmlalt`, `bfcvt`). It covers both unpredicated and predicated `movprfx` prefixes to ensure the assembler accepts the architecturally legal pairings. Study note: this file is about instruction sequencing legality, not operand-range coverage.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-bfscale-bad.s`
Negative test for `bfscale` and SME2 tuple `bfmul` forms. It rejects wrong predicate modes, mismatched tuple sizes, untied tuple groups, illegal tuple widths, and invalid scalar source registers. Study note: the file is useful because `bfscale` and tuple `bfmul` have similar-looking syntax but different tying constraints.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-bfscale-sme2.s`
Positive SME2 BF16 scaling/multiply test. It covers scalar-vector `bfscale` plus pair/quad tuple `bfscale` and `bfmul`, in both tuple+scalar and tuple+tuple forms, with edge registers and complete group tying; integration-wise this validates the SME2 BF16 tuple arithmetic encodings. Study note: the section names (`bfscale_2x1`, `bfmul_4x4`, etc.) map directly onto operand-group geometry.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-bfscale-sve2.s`
Positive SVE2 BF16 `bfscale` test with many valid `movprfx` combinations. It exercises predicated BF16 scaling across edge `z`/`p` registers and checks both unpredicated and predicated prefixes that preserve legality. Study note: compared with the SME2 file, this one stays in scalar-vector SVE2 space and focuses more on prefix interaction than tuple geometry.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-bitperm.s`
Positive SVE bit-permutation test for `bdep`, `bext`, and `bgrp` across `.b/.h/.s/.d`. It simply enumerates destination/source edge-register combinations to ensure all element widths are wired into the assembler and encoder. Study note: because the operand shape is uniform, this is mainly opcode table coverage rather than semantic edge testing.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-dup.s`
Positive immediate-materialization test for `dup` and `mov` into SVE vector elements. It explores signed/unsigned boundaries, wraparound encodable constants, and `lsl #8` shifted-immediate forms across `.b/.h/.s/.d`; integration-wise this validates immediate canonicalization and alias handling between `dup` and `mov`. Study note: many values are chosen to sit exactly on encoding boundaries, so this file is a good reference for what the assembler will accept verbatim.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-f16f32mm.s`
Positive matrix multiply test for `fmmla` from FP16 inputs to FP32 outputs. It covers plain usage and valid `movprfx` combinations on edge registers, so it exercises both mnemonic support and prefix legality for the FP16-to-FP32 matrix extension. Study note: the split into `a:` and `b:` blocks cleanly separates raw encodings from prefixed forms.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-fexpa.s`
Minimal positive test for `fexpa` over `.h/.s/.d` element widths with edge registers. Its integration role is straightforward assembler/encoder coverage for the exponential-approximation instruction across supported widths. Study note: because source and destination widths are tied, the interesting part is width availability rather than operand-shape variation.
