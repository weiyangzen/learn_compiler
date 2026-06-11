## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-mop4-i16i64.s`
Exercises valid SME `mop4` encodings that accumulate into `za?.d` from 16-bit inputs (`z?.h`), covering signed/unsigned and mixed-sign variants: `smop4{a,s}`, `sumop4{a,s}`, `umop4{a,s}`, `usmop4{a,s}`. It systematically varies ZA bank indices (`za0`, `za7`), scalar vs paired Z operands, and edge register numbers (`z14`, `z30`, `z31`) to stress operand class/range handling. This integrates as a positive assembler parser/encoder test for the i16->i64 widening forms; the main study point is the operand grammar symmetry between single-register and `{zN-zN+1}` tuple forms.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-mop4-invalid.s`
Negative coverage for `mop4` forms: wrong accumulator element sizes (`za0.s` where `.d`/expected shape differs), wrong source element widths, and illegal register/tile tuple selections. It mixes `bfmop4a`, `fmop4a`, `smop4a`, and `umop4a` so the assembler must reject both mnemonic-specific typing errors and tuple alignment/range violations. Integration role is error-path validation for operand checking; risk to watch is overlap with positive cases that could mask a too-permissive parser.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-mop4.s`
Main positive test matrix for SME `mop4` instructions, covering BF16, FP, signed, unsigned, and mixed-sign multiply-outer-product families in 32-bit ZA accumulators (`za?.s`). Important symbols are the instruction families `bfmop4*`, `fmop4*`, `smop4*`, `sumop4*`, `umop4*`, `usmop4*`; each is exercised across scalar/tuple sources and boundary registers. It depends on gas recognizing SME tuple syntax and mnemonic-specific element-width rules; as study notes, this file is effectively the canonical operand-combination grid for `mop4` parsing.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-nosve-1.s`
Tiny negative/feature-gating file with ordinary SVE/SME-looking mnemonics (`abs`, `adclb`, `addha`) intended for a “no SVE” configuration path. The important point is not instruction diversity but that the assembler should reject or gate these when the required architecture extension is absent. It integrates with option/feature tests rather than encoder detail; study note: this is a capability-check sentinel, not an operand-matrix test.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop-b16b16.s`
Positive tests for BF16 `tmopa` tile-multiply forms accumulating into `za?.h`. `bftmopa` is exercised over ZA bank selection, tuple base/end registers, broadcast source register choices, and lane indices like `z20[0]` / `z20[3]`. Dependency is the SME tile-op grammar with tuple + scalar + indexed lane operands; the notable risk area is lane-index and allowed source register range validation.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop-f16f16.s`
Same structure as the BF16 file but for floating `ftmopa` with 16-bit sources and 16-bit accumulator lanes. It checks valid tuple boundaries, scalar source extremes, indexed lane operands, and legal ZA bank numbers. Integration role is positive encoder coverage for the pure-FP half-precision TMOP form; study note: compare directly against `sme-tmop-b16b16.s` to see mnemonic-only semantic shifts.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop-f8f16.s`
Valid `ftmopa` cases using 8-bit tuple/scalar inputs and halfword ZA accumulation (`za?.h`). The operand matrix is identical in shape to the other TMOP smoke files, but here the element widths force a different encoding/validation path. It mainly guards width-sensitive parsing and tuple-element-kind checks.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop-f8f32.s`
Positive TMOP coverage for 8-bit inputs accumulating into `za?.s`. It varies ZA bank, tuple base, scalar source register, and lane index exactly as other TMOP files do. Integration-wise this ensures the assembler distinguishes the widened accumulator shape from the halfword-accumulator cases.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop-invalid.s`
Negative tests for TMOP operand typing and index bounds: wrong tuple element widths, wrong mnemonic/width pairings (`stmopa`, `utmopa`, `bftmopa`), and out-of-range lane indices like `z20[4]`. It is tightly coupled to the valid TMOP files as the rejection counterpart. Study note: this file shows the minimal set of invalid axes the parser is expected to diagnose.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop.s`
Comprehensive positive TMOP suite spanning `bftmopa`, `ftmopa`, `stmopa`, `sutmopa`, `ustmopa`, and `utmopa` with multiple element-width combinations. It exercises ZA bank ranges, tuple size/layout, broadcast source register ranges, and lane-index legality. This is the central positive parser/encoder test for TMOP forms; the main risk area is confusing similar mnemonics that share syntax but differ in width/sign rules.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme.s`
Baseline SME instruction coverage file for classic SME rather than SME2: add-to-ZA ops (`addha`, `addva`), multiply-outer-product families, register aliases via `.req`, and scalar-vector-length ops (`addspl`, `addsvl`, `rdsvl`). Important symbols are the representative mnemonics and the alias definitions `foo`, `bar`, `baz`, which verify alias substitution against ZA registers. It integrates as a broad smoke test for multiple assembler subsystems: SME instruction parsing, register aliasing, and immediate range checks on SVL/SPL operations.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-1-invalid.s`
Large negative suite for SME2 `mov`/`mova` transfers between ZA tiles/slices and Z register tuples. It targets wrong tuple sizes, wrong ZA slice names (`za0h`, `za1v`, etc.), illegal W selector registers/ranges, bad slice ranges like `0:1`/`0:3`, and invalid `vgx2`/`vgx4` annotations. Integration role is strict operand-validation coverage for the many slice-addressing grammars; study note: this file documents the constraint surface more clearly than the positive companion.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-1.s`
Positive coverage for SME2 ZA/Z movement syntax: `mov` and `mova` both directions, full ZA rows/quarters, horizontal/vertical slices (`za0h`, `za0v`, etc.), two-register and four-register tuples, and raw `.inst` encodings for valid/invalid MOVA opcodes. Important details are tuple alignment patterns and selector syntax like `za0h.b[w12, 0:1]`. It integrates as the main acceptance suite for ZA movement grammar and exact encodings; the embedded `.inst` lines are useful study anchors for hand-checking opcode decoding.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-10-invalid.s`
Negative tests for grouped-register SIMD arithmetic like `fmax`, using malformed tuple lengths, misaligned tuple starts, wrong scalar lane registers, and mismatched tuple-vs-tuple shapes. It covers both two-register and four-register tuple forms and both scalar-third-operand and tuple-third-operand variants. This is a parser strictness test for SME2 grouped-Z syntax rather than a semantic arithmetic test.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-10.s`
Very broad positive suite for grouped-register arithmetic on 2-register and 4-register tuples: `fmax`, `fmaxnm`, `fmin`, `fminnm`, `smax`, `smin`, `sqdmulh`, `srshl`, `umax`, `umin`, `urshl`. It spans `b/h/s/d` element sizes where applicable and tests tuple-to-scalar and tuple-to-tuple forms. Integration-wise this is a major acceptance grid for SME2 grouped-Z instruction parsing; study note: repeated structure makes it a good reference for legal tuple alignment rules.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-11-invalid.s`
Negative cases for SME2 `fmla` ZA-accumulate forms using scalar indexed lanes, scalar broadcast registers, and tuple operands. It deliberately breaks ZA selectors, `vgx2`/`vgx4` usage, tuple length/alignment, lane indices, register bounds, and even token classes (`za[...]` without `.s`, plain `z0`). Integration role is operand-diagnostic coverage for one of the more syntactically dense SME2 instruction families.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-11.s`
Positive `fmla`/`fmls` coverage for ZA single-cell accumulators using tuple plus lane-indexed scalar or tuple plus scalar/tuple source forms. Important symbols include the selector syntax `za.s[w8, 0]`, `vgx2`/`vgx4` modifiers, and uppercase spelling variants that confirm case-insensitive parsing. It integrates as a core acceptance suite for accumulation forms that mix ZA addressing with grouped Z sources.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-12-invalid.s`
Negative coverage for widening multiply-accumulate/subtract families such as `bfmlal`, rejecting bad ZA slice ranges, wrong lane indices, wrong tuple lengths, width mismatches, and illegal `vgx` modifiers. It covers scalar source, tuple source, and tuple-tuple forms. Study note: the invalid set effectively documents the exact admissible slice syntax (`w8, 0:1`) for these two-lane accumulators.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-12.s`
Large positive matrix for `bfmlal`, `bfmlsl`, `fmlal`, `fmlsl`, `smlal`, `smlsl`, `umlal`, `umlsl` into `za.s[w?, a:b]`. It validates scalar, tuple, tuple+indexed-lane, and tuple-tuple sources, along with `vgx2`/`vgx4` grouped forms and uppercase spelling. Integration role is major coverage of widening ZA slice accumulators; the main study point is how tuple length determines whether `vgx2` or `vgx4` is legal.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-13-invalid.s`
Negative tests for 4-lane widening byte multiply-accumulate forms like `smlall`. It attacks bad ZA target syntax, illegal slice widths/ranges, wrong `vgx` mode, width mismatches, bad lane indices, and illegal tuple relationships for both scalar-lane and tuple/tuple inputs. This file is primarily about enforcing the larger 4-lane accumulator addressing grammar.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-13.s`
Positive suite for `smlall`, `smlsll`, `umlall`, `umlsll`, all accumulating into `za.s[w?, 0:3]`-style slices from byte inputs. It systematically checks scalar-lane, tuple-lane, scalar broadcast, and tuple-tuple forms across aligned two-register and four-register tuple groupings. It integrates as the valid counterpart to the previous invalid file and is a useful reference for legal 4-lane ZA slice ranges.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-14-invalid.s`
Small negative file for `sumlall` rejecting null operands and illegal operand shapes like plain scalar-vs-scalar or tuple-vs-tuple forms that are not supported for that mnemonic in this encoding family. It exists mainly to ensure mnemonic-specific restrictions survive copy/paste similarities with `smlall`/`umlal*`. Study note: concise but high-signal for family-specific parser branching.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-14.s`
Positive coverage for `sumlall` and `usmlall`, using byte sources into `za.s[w?, 0:3]` slices with scalar-lane, tuple-lane, and scalar broadcast forms. It mirrors the 4-byte grouped patterns seen in `sme2-13.s` but for mixed-sign accumulation mnemonics. Integration role is to validate these more specialized signed/unsigned mixed forms without reusing tuple-tuple encodings that their invalid companion rejects.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-15-invalid.s`
Negative cases for `bfdot`, stressing illegal operand kinds, ZA target sizes, bad tuple lengths, bad lane indices, invalid `vgx` mode, malformed grouped tuples, and even malformed ZA subrange syntax like `w8, 0:3`. It checks scalar-indexed, scalar-broadcast, tuple-broadcast, and tuple-tuple dot-product syntaxes. This is a dense error-surface map for BF16 dot-product parsing.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-15.s`
Positive tests for `bfdot`, `fdot`, and `usdot` over ZA scalar cells, with tuple+lane, tuple+broadcast scalar, and tuple+tuple grouped forms. It also validates `vgx2` and `vgx4` selection and mixed case mnemonics. Integration role is core acceptance coverage for SME2 dot-product syntax families that share structure but differ in element semantics.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-16-invalid.s`
Negative suite for `sdot`/`udot` with many of the same invalid axes as `bfdot`: wrong widths, illegal tuple spans, bad lane indices, invalid grouped forms, malformed ZA selectors, and invalid subrange syntax. It ensures integer dot-product families enforce distinct width rules from BF16/FP variants. Study note: compare against `sme2-15-invalid.s` to see where rules are shared vs mnemonic-specific.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-16.s`
Positive coverage for integer dot products `sdot` and `udot`, with both halfword- and byte-based grouped sources where legal. It exercises lane-indexed forms, scalar broadcast forms, tuple-tuple forms, and `vgx2`/`vgx4` variants with mixed case spellings. This is the main valid grammar reference for signed vs unsigned dot-product grouped forms.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-17-invalid.s`
Compact negative file for `sudot`, rejecting null operands and wrong element-width families (`.h`-based or tuple-tuple forms). It documents that `sudot` here is expected only in the byte-source grouped syntax seen in the positive file. Integration-wise it protects mnemonic specialization from over-accepting `sdot`-style forms.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-17.s`
Positive `sudot` coverage for ZA scalar-cell accumulation from four-byte grouped tuples, with lane-indexed and scalar-broadcast source variants plus `vgx2`/`vgx4` grouped modes. Register boundary and mixed-case forms are included. Study note: this is the minimal valid form set for the mixed-sign dot mnemonic.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-18-invalid.s`
Negative tests for `bfvdot`/`fvdot`, including bad ZA target types, width mismatches, malformed tuple ranges, illegal `vgx4` usage for 2-register groups, and invalid lane indices. It is narrower than the general dot-product invalid files because these mnemonics only support a subset of grouped forms. Integration role is encoder-gating for vertical dot-product variants.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-18.s`
Positive `bfvdot` and `fvdot` coverage using ZA scalar-cell targets, halfword tuple sources, lane indexing, and `vgx2` grouped selection. Mixed-case spellings and boundary registers are included. It serves as the acceptance suite for the vertical BF16/FP dot-product subset.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-19-invalid.s`
Negative file for `svdot`/`uvdot`, rejecting wrong target widths, wrong tuple shapes, invalid `vgx` modifiers, malformed tuple lengths, and bad lane indices for both halfword and byte source families. The split between `.h`-source and `.b`-source blocks shows the assembler must distinguish multiple encodings under the same mnemonic family. Good study case for width-dependent grouped syntax.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-19.s`
Positive suite for `svdot` and `uvdot`, covering halfword-source `vgx2` forms and byte-source `vgx4` forms. It checks lane indexing, boundary tuple starts, and mixed-case parsing. Integration role is valid coverage for the “vector dot” mnemonics that are narrower than the full `sdot`/`udot` families.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-2-invalid.s`
Extensive negative matrix for SME2/SVE2p1 multi-vector `ld1b` addressing. It rejects bad tuple lengths and alignments, wrong predicate kinds (`p8` vs `pn8/z`), bad base/index register classes, illegal immediate/mul-vl ranges, bad indexed addressing shifts/extensions, and malformed non-contiguous register lists. Integration role is major address-parser robustness coverage; study note: this file effectively enumerates the legal tuple/register-address constraints for the byte load/store family.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-2-sve2p1.s`
Positive `ld1b`/`ldnt1b`/`st1b`/`stnt1b` coverage explicitly labeled for SVE2p1-style syntax, using contiguous tuples, strided pair/quad register lists, base+VL immediate, and base+index addressing. It validates predicate-as-counter registers (`pn8`, `pn15`) and both load/store non-temporal variants. This integrates as a feature-specific acceptance suite for streaming multi-vector memory ops.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-2.s`
Broad positive suite for the same byte load/store families, but including more tuple-list forms like `{z0.b, z8.b}` and `{z0.b, z4.b, z8.b, z12.b}` in addition to contiguous ranges. It covers plain, non-temporal, immediate VL-offset, and indexed-address forms. Study note: together with the invalid file, this is the best reference for the assembler’s accepted grouped-memory syntax.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-20-invalid.s`
Negative tests for `suvdot`, rejecting null operands, wrong widths, wrong target kinds, malformed tuple lengths, illegal `vgx` choice, bad tuple starts, and lane-index/register-range errors. It is the rejection counterpart to the byte-only mixed-sign vector-dot family. The narrow mnemonic scope makes it mainly a type/shape validator.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-20.s`
Positive coverage for `suvdot` and `usvdot`, both using four-byte grouped tuple sources and byte lane/scalar inputs into `za.s[w?, cell]`. It checks `vgx4`, lane indices, boundary tuple starts, and mixed-case spelling. Integration role is valid acceptance coverage for these mixed-sign vertical dot variants.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-21-invalid.s`
Negative file for predicate-controlled outer-product ops like `bmopa`, targeting wrong accumulator type/size, illegal predicate registers (`p8`), and out-of-range ZA banks (`za4.s`). It is concise but directly tests the operand-type contract: ZA `.s`, low predicate range, and scalar `z?.s` sources. Good sanity test for mnemonic family gating.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-21.s`
Positive acceptance suite for `bmopa`, `bmops`, `smopa`, `smops`, `umopa`, and `umops`. It varies ZA banks, predicate masks, and source Z registers while keeping the expected accumulator and source element widths. Integration role is baseline validity coverage for predicate-masked SME2 outer-product families.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-22-invalid.s`
Negative tests for `fclamp`, `sclamp`, `uclamp` grouped-destination forms, rejecting bad destination tuple lengths, wrong element sizes, and misaligned or non-contiguous tuples. It focuses on grouped destination validation rather than arithmetic behavior. Study note: clamp mnemonics use simpler syntax, so invalid coverage is mostly about tuple-shape legality.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-22.s`
Positive grouped clamp coverage across floating, signed, and unsigned forms for `h/s/d` and `b/h/s/d` widths as appropriate. It systematically tests 2-register and 4-register destination groups, boundary starts, and scalar lower/upper bound registers. Integration role is a clean grouped-Z syntax acceptance grid with low semantic noise.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-23-invalid.s`
Negative file for pair/quad conversion group ops such as `fcvtzs`, rejecting null operands, wrong source/destination widths, bad destination tuple forms, and misaligned register pairs. It confirms that the assembler enforces the specific pairwise mapping between a tuple source and a matching destination pair/quad. Useful study note: invalid examples clarify directionality.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-23.s`
Positive grouped conversion suite for `fcvtzs`, `fcvtzu`, `frinta`, `frintm`, `frintn`, `frintp`, `scvtf`, and `ucvtf`. It covers two-register and four-register grouped moves from tuple sources to paired or quad destinations. Integration role is grouped register-conversion acceptance coverage with strong emphasis on tuple alignment.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-24-invalid.s`
Negative coverage for narrowing FP/BF16 conversions `bfcvt`, `bfcvtn`, `fcvt`, `fcvtn`. Errors include null operands, wrong source tuple sizes, wrong destination widths, and invalid source element types. This primarily validates width discipline between grouped FP source tuples and single vector destinations.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-24.s`
Positive narrowing conversion tests from grouped `s` tuples into halfword destinations via `bfcvt`, `bfcvtn`, `fcvt`, `fcvtn`. It exercises boundary register pairs and representative nontrivial register choices. Integration role is the valid counterpart ensuring the assembler emits grouped-source narrowing conversions correctly.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-25-invalid.s`
Negative tests for saturating grouped conversions `sqcvt`, `sqcvtu`, `uqcvt`, covering illegal dest/source widths, misaligned tuples, and wrong tuple lengths. It also demonstrates family-specific source size expectations, e.g. `.s -> .h/.b` and `.d -> .h`. This is mostly width/arity validation.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-25.s`
Positive grouped saturating conversion suite for `sqcvt`, `sqcvtu`, and `uqcvt`. It covers `.s -> .h/.b` and `.d -> .h` grouped narrowing across 2-register and 4-register tuple sources. Study note: this file is a compact reference for legal source tuple widths per destination width.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-26-invalid.s`
Negative companion for the narrower `*cvtn` grouped conversions (`sqcvtn`, `sqcvtun`, `uqcvtn`), focusing on bad tuple lengths/alignment and invalid source widths. The invalid surface is smaller because the mnemonic family itself is narrower. Integration role is regression coverage for tuple-shape checking.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-26.s`
Positive tests for `sqcvtn`, `sqcvtun`, and `uqcvtn`, using four-register `s` or `d` grouped sources narrowed into single destination vectors. It validates boundary tuple starts and representative middle-register cases. This is essentially the accepted grammar snapshot for grouped saturating narrow conversions.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-27-invalid.s`
Negative suite for grouped immediate rounding shifts `sqrshr`, including wrong dest widths, wrong tuple lengths, illegal immediate ranges, wrong source widths, and using `.equ` aliases as non-immediate operands without `#` where invalid. It also includes comments noting “double error” cases. Integration role is to verify both parser and immediate-range diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-27.s`
Positive tests for `sqrshr`, `sqrshru`, and `uqrshr` on grouped `s` and `d` sources, including immediates expressed via `.equ` aliases after `#`. It also embeds `.inst` lines labeled invalid, likely to ensure exact opcode rejection/diagnostics for reserved encodings. Study note: this file is valuable for immediate-range boundaries (`#16`, `#32`, `#64`).

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-28-invalid.s`
Negative companion for grouped rounding-narrow shifts (`sqrshrn`, `sqrshrun`, `uqrshrn`), checking bad tuple starts, bad immediate ranges, and wrong source widths. It is simpler than `sme2-27-invalid.s` because only the narrowing forms are in scope. Integration role is precise range and arity validation.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-28.s`
Positive grouped narrowing-rounding-shift coverage for `sqrshrn`, `sqrshrun`, and `uqrshrn`. It exercises `.s -> .b` and `.d -> .h` grouped source patterns with boundary immediates and tuple starts. This is the canonical valid grammar snapshot for these narrow shift families.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-29-invalid.s`
Negative tests for unpack operations `sunpk` and `uunpk`, covering wrong destination/source widths, malformed pair/quad destination groups, misaligned tuples, and invalid tuple-to-tuple width progressions. It shows both single-source-vector and grouped-source forms being rejected when width progression is wrong. Good study file for unpack typing rules.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-29.s`
Positive coverage for signed/unsigned unpack instructions `sunpk` and `uunpk`, from `b->h`, `h->s`, and `s->d`, with both paired destinations and grouped 4-register destinations sourced from 2-register tuples. It validates boundary starting registers and contiguous tuple requirements. Integration role is grouped widening-conversion acceptance coverage.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-3-invalid.s`
Negative matrix for grouped `ld1d` addressing, mirroring the byte-load invalid file but for 64-bit elements and scaled indexed addressing (`lsl #3`). It rejects bad tuple shapes, wrong predicates, illegal base/index classes, wrong shift amounts, and malformed strided pair/quad lists. This is strict address and tuple-shape validation for doubleword multi-vector ops.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-3-sve2p1.s`
Positive SVE2p1-style grouped `ld1d`/`ldnt1d`/`st1d`/`stnt1d` coverage with contiguous tuples, VL immediates, and scaled register-index forms. It stresses accepted `lsl #3` syntax and predicate-counter operands. Integration role is feature-level acceptance for doubleword grouped memory instructions.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-3.s`
Broad positive grouped `ld1d`/`ldnt1d`/`st1d`/`stnt1d` suite, including contiguous tuples and strided pair/quad lists like `{z0.d, z8.d}` and `{z0.d, z4.d, z8.d, z12.d}`. It covers base+VL immediate and base+scaled-index addressing. Study note: this is the doubleword analogue of `sme2-2.s`, useful for comparing element-size-dependent addressing rules.
