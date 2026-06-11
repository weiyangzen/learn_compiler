## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-invalid.s`
Purpose: large negative-coverage SVE assembler test; nearly every line is intended to be rejected unless annotated `// OK`. It exercises operand class checking, register-number bounds, lane qualifiers, predicate forms, addressing modes, immediate encodings, alias handling, and prefixability boundaries across much of the SVE ISA. Dependencies/integration: raw GAS input for AArch64 SVE parsing; marked-valid lines define acceptance edges inside an otherwise invalid corpus. Risks/study notes: this file is a regression net for parser ambiguities and diagnostic drift; the `OK` lines are the key study anchors for valid ranges, especially around `movprfx`, loads/stores, shifts, bitmask immediates, and floating immediate forms.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-ldff1-invalid.s`
Purpose: focused regression test for PR22988-style misparsing of `ldff1*` addressing forms. Important symbols are the deliberately invalid vector-base forms like `[z1.d]` and ambiguous scalar forms like `[x1, x1]`, which comments say were previously accepted as other encodings. Integration role: ensures GAS rejects illegal first-fault load syntaxes instead of silently canonicalizing them. Risk: exactly the kind of bug that produces wrong machine code while looking superficially valid.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-missing-qualifiers.s`
Purpose: negative test for instructions that require explicit element qualifiers or structured operand forms. It targets newer/less common mnemonics such as `fmmla`, `bfscale`, `bfmul`, `smmla`, `ld1rob`, and `luti*`, using omitted or mismatched qualifiers like bare `z0` or malformed register lists. Integration role: parser/diagnostic coverage for qualifier enforcement. Study note: this is useful for identifying which instructions do not permit implicit lane-size deduction.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx-mm.s`
Purpose: positive MOVPRFX compatibility test specifically for matrix-multiply and dot-product instructions. The repeated pattern `movprfx z17, z0` followed by `smmla/ummla/usmmla/usdot/sudot/fmmla` checks that these destructive operations are accepted after an unpredicated prefix. Dependencies: SVE matrix-multiply-family encodings. Risk/study note: highlights that MOVPRFX legality is instruction-specific, not a blanket rule.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx.s`
Purpose: broad positive syntax matrix for `movprfx` itself, covering uppercase/lowercase, full-register and element-sized forms, `/z` and `/m` predicates, multiple predicate registers, and extreme vector register numbers. Important symbols are the exhaustive combinations of `z0/z1/z31` and `p0/p2/p7` across `.b/.h/.s/.d`. Integration role: validates canonical parsing and case-insensitivity of the prefix instruction. Study note: this file establishes the accepted surface syntax before later files test sequencing rules.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_1.s`
Purpose: minimal valid MOVPRFX sequence. Configuration is explicit with `.text` and `.arch armv8-a+sve`; `movprfx z1.s, p1/m, z3.s` is immediately consumed by `neg z1.s, p1/m, z2.s`. Integration role: baseline “no diagnosis” case for predicated prefix blocks. Study note: predicate mode and destination width match exactly.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_10.s`
Purpose: invalid MOVPRFX usage where the following instruction changes destination element width. `movprfx z1.s, p1/M, z0.s` is followed by `neg z1.d, p1/m, z2.d`, so the prefixed destination no longer matches size. Integration role: enforces width-consistency diagnostics in prefix blocks. Risk: silent acceptance would make dependency tracking between prefix and consumer incorrect.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_11.s`
Purpose: positive case for unpredicated MOVPRFX followed by a predicated operation of different visible width. `movprfx z1, z0` then `neg z1.d, p0/m, z2.d` shows the unpredicated form can feed any allowed consumer width. Study note: this contrasts with predicated MOVPRFX, which is much stricter.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_12.s`
Purpose: valid predicated MOVPRFX with zeroing form. `movprfx z1.s, p1/z, z3.s` followed by merging `neg z1.s, p1/m, z2.s` shows zeroing prefix can still legally pair with the next instruction when destination/predicate rules are satisfied. Integration role: tests a subtle accepted combination. Risk: easy area for over-restrictive diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_13.s`
Purpose: invalid case where the prefixed register is reused as an input operand in the consumer. The label `bar:` proves a local label between prefix and consumer does not break sequence tracking; the error is semantic, not control-flow related. Study note: MOVPRFX consumer may destructively use the destination, but not arbitrarily read it as a normal source.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_14.s`
Purpose: invalid predicated MOVPRFX sequence due to predicate mismatch. `movprfx` uses `p1/m`, while `neg` uses `p0/m`. Integration role: validates that GAS carries predicate identity across the prefix-consumer pair, not just destination register identity.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_15.s`
Purpose: invalid case where a predicated MOVPRFX is followed by an unpredicated instruction (`orr`). This checks the rule that predicated prefix blocks must be consumed by a compatible predicated SVE instruction at `PC+4`. Risk: accepting this would make MOVPRFX act like a general move, which is not the intended contract here.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_16.s`
Purpose: positive width-conversion special case. `movprfx z1.s, p1/m, z3.s` followed by `fcvt z1.s, p1/m, z2.h` shows a consumer where source and destination widths differ internally, but the prefixed destination width remains valid. Study note: this file marks `fcvt` as having special prefix-width handling.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_17.s`
Purpose: negative counterpart to `_16`. `fcvt z1.d, p1/m, z2.h` requires the prefixed destination to be the wider form, but `movprfx` used `z1.s`. Integration role: confirms GAS models per-instruction width rules rather than a generic “same register name is enough” rule.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_18.s`
Purpose: invalid case where predicated MOVPRFX is followed by an unpredicated immediate `add`. It reinforces that the next instruction must itself be a compatible predicated SVE consumer. Study note: the failure is about instruction class, not destination register reuse.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_19.s`
Purpose: valid unpredicated MOVPRFX feeding a predicated destructive `add`. `movprfx z1, z3` then `add z1.s, p1/m, z1.s, z2.s` demonstrates that the unpredicated prefix is allowed before a merging predicated operation. Risk/study note: this is a useful contrast with predicated-prefix restrictions.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_2.s`
Purpose: invalid case where the prefixed destination `z1` is not used by the following SVE instruction. Integration role: checks that a prefix block must be consumed immediately and specifically. Study note: the consumer being an SVE instruction is insufficient if it targets another register.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_20.s`
Purpose: invalid unpredicated MOVPRFX followed by an unpredicated SVE instruction that is not prefix-compatible. `add z1.s, z2.s, z2.s` lacks the destructive/merge pattern needed for legal prefix use. Risk: shows MOVPRFX legality depends on the consumer encoding shape, not only on SVE membership.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_21.s`
Purpose: positive destructive-operation case. `add z1.s, p1/m, z1.s, z2.s` legally uses the prefixed destination as the destructive source where the instruction semantics require it. Study note: this is the core accepted pattern many negative cases are measured against.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_22.s`
Purpose: invalid destructive-use overreach. `add z1.s, p1/m, z1.s, z1.s` uses the prefixed destination in more places than allowed. Integration role: ensures GAS distinguishes “required destructive source” from “arbitrary repeated source operand” usage.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_23.s`
Purpose: macro-driven negative coverage for instructions explicitly not allowed after predicated MOVPRFX. The `test_sametwo` and `test_samethree` macros expand `incp/decp/sqincp/sqdecp/clasta/clastb` across lane sizes. Integration role: broadens rule coverage with compact source. Risk/study note: macro expansion means one source line represents many diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_24.s`
Purpose: tests BIC and immediate-alias special cases after MOVPRFX. It distinguishes allowed predicated vector `bic`, disallowed unpredicated vector `bic`, and allowed immediate aliases that map onto prefixable logical-immediate instructions (`bic/eon/orr`). Study note: this file is about mnemonic alias semantics, not just textual opcode matching.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_25.s`
Purpose: tests CPY/FM0V special handling after MOVPRFX, including predicate width quirks and architectural register aliasing. Valid cases cover immediate, scalar, and SIMD&FP sources; invalid cases cover predicate mismatch, zeroing predicate, and use of `d1` when `z1.d` is the prefixed destination. Risk: alias-heavy instructions are easy places for assembler legality checks to drift.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_26.s`
Purpose: macro-based special-case coverage for conversion and shift instructions after MOVPRFX. `test_cvt` checks that the prefix destination must match the wider architectural effect for `fcvt/fcvtzs/fcvtzu/scvtf/ucvtf`; `test_shift` checks strict destination-size matching for `lsl/lsr/asr` with vector shift operands. Integration role: captures instruction-family-specific MOVPRFX width rules.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_27.s`
Purpose: short regression around immediate floating move aliases after MOVPRFX. It pairs `movprfx z0, z1` with `fmov z0.s, p0/m, #1.0` and `fcpy z0.s, p0/m, #1.0`, likely checking both accepted spellings/aliases against prefixability. Study note: no comments, so the file mainly documents acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_28.s`
Purpose: BF16-specific MOVPRFX coverage enabled by `.arch armv8-a+sve+bf16`. It marks valid and invalid pairings for `bfcvt` and explicitly rejects `bfcvtnt` as not prefixable, while also testing width requirements for predicated prefixes. Risk: extension-gated instructions often need separate legality tables from base SVE.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_3.s`
Purpose: invalid case where the prefixed register is consumed as an input in the next valid SVE instruction. `neg z1.s, p0/m, z1.s` is exactly the hazard later files distinguish from legal destructive forms. Integration role: helps ensure operand-role analysis is correct, not just register-name matching.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_4.s`
Purpose: invalid dangling MOVPRFX block. The file ends after `movprfx z1, z0`, so the required immediate consumer never appears. Study note: checks end-of-input cleanup in prefix state tracking.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_5.s`
Purpose: positive case proving a label between MOVPRFX and its consumer does not invalidate the sequence. `bar:` precedes a valid `neg z1.s, p0/m, z2.s`. Integration role: distinguishes labels from actual instruction/section-flow barriers.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_6.s`
Purpose: double-error case. A second `movprfx` opens before the first is consumed, and the second sequence then feeds an invalid consumer using `z2` as input. Study note: this file stresses assembler state management and multi-diagnostic behavior, not only single-rule failure.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_7.s`
Purpose: invalid section transition while a MOVPRFX sequence is open. Starting `.section foo` before the consumer should force a diagnostic. Integration role: checks that prefix state is scoped across section switches and must be closed before control leaves the current sequence context.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_8.s`
Purpose: variant of `_7` where the eventual consumer appears in the new section. The test ensures that even a textually adjacent valid instruction cannot satisfy a prefix opened in another section. Risk: prevents accidental cross-section pairing by naive assemblers.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_9.s`
Purpose: invalid case where the instruction at `PC+4` is non-SVE (`mov x0, sp`). The later `neg` should not retroactively consume the prefix. Integration role: confirms exact adjacency requirements for MOVPRFX sequences.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-reg-diagnostic.s`
Purpose: diagnostic test for symbol names that collide with register spellings via `.equ x0, 0`, `.equ s0, 0`, `.equ z0, 0`, etc. It checks when GAS should interpret tokens as registers, immediates, compatibility aliases, or plain expressions across instructions like `cmeq`, `ldr`, `mov`, `and`, `lsl`, `adr`, and `svc`. Risk/study note: this is about parser precedence and error quality; it documents many “compatibility” cases where vector/predicate-looking names are tolerated as constants.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-sme2-1-invalid.s`
Purpose: negative coverage for SME2.1 `pn` predicate-as-counter operands. It rejects wrong element sizes for `pfalse`, illegal moves between `pn` and ordinary predicates, and invalid `ldr/str` base or displacement forms including `xzr` base and out-of-range `mul vl` offsets. Integration role: ensures SME2.1 syntax is not accepted too loosely by reusing SVE predicate rules.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-sme2-1.s`
Purpose: positive SME2.1 syntax test. It accepts `pfalse pn*.b`, `mov pnX.b, pnY.b`, and `ldr/str pnN, [...]` with legal base registers and `mul vl` offsets in range `[-256, 255]`. Study note: this file establishes the valid subset that the preceding invalid file negates, especially for bare `pn` memory syntax without explicit `.b` on loads/stores.
