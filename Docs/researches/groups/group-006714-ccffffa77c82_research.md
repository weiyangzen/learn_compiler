## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1d-diagnostics.s`
Negative MC test for SME `st1d` parsing/validation. It exercises matrix operand shape (`za[0-7]{h|v}.d`), selector register range `w12-w15`, lane offset range `[0,1]`, predicate restriction `p0-p7` without `/z` or `/m`, and memory operand form with required `lsl #3`; all checks are driven by `llvm-mc -mattr=+sme` plus `FileCheck` line-anchored diagnostics. Integration role is assembler diagnostic coverage for 64-bit tile stores; risk is mostly brittleness because exact error text and operand-order parsing are asserted.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1d.s`
Positive encoding/disassembly test for SME `st1d` horizontal and vertical tile stores, including brace and alias forms. Key configuration is the standard LLVM MC round-trip matrix: encode under `+sme`, reject without SME, disassemble known encodings, and confirm `<unknown>` under `-sme`; operands show the legal address form `[xN, xM, lsl #3]` or `[sp]`. Study note: this file effectively documents the bit-pattern split between `za?h.d` and `za?v.d` while also pinning alias normalization to braced syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1h-diagnostics.s`
Diagnostic companion for `st1h`, same structure as `st1d-diagnostics.s` but with halfword-specific constraints. Important differences are legal tiles `za[0-1]{h|v}.h`, selector offset range `[0,7]`, and indexed memory requiring `lsl #1`. Integration role is width-specific parser validation; main risk is duplicated rule coverage across store-width variants, so changes to shared diagnostics can require coordinated edits.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1h.s`
Assembler/disassembler coverage for legal SME `st1h` forms. It verifies horizontal and vertical encodings, alias spellings without braces, SME gating, unknown disassembly when SME is absent, and encode-disassemble round trips; operand samples demonstrate the halfword lane range and `lsl #1` addressing scale. Study note: tile index space shrinks to `za0/za1`, matching the narrower element width.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1q-diagnostics.s`
Negative test for quadword tile stores `st1q`. It checks legal matrix names `za[0-15]{h|v}.q`, enforces `w12-w15`, requires the lane offset be exactly `0`, forbids predicate qualifiers, and requires indexed memory with `lsl #4`. Integration role is guarding the largest-tile store syntax; risk is that diagnostics around “immediate must be 0” are stricter than the range-style messages used by other widths.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1q.s`
Positive test set for `st1q`, covering full horizontal/vertical space and both braced and unbraced spellings. The RUN lines follow LLVM’s standard MC/object/disassembly/round-trip pattern, and operand choices show the 16-tile namespace plus scaled addresses with `lsl #4`. Study note: compared with `st1d/st1w/st1h`, the lane selector is structurally simplified because only offset `0` is legal.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1w-diagnostics.s`
Negative parser/semantic coverage for SME `st1w`. Legal matrix forms are `za[0-3]{h|v}.s`; the selector register must be `w12-w15`, the selector offset is `[0,3]`, predicates are restricted to plain `p0-p7`, and indexed memory must use `lsl #2`. Integration role is width-specific regression protection for 32-bit tile store operand rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1w.s`
Positive assembler test for `st1w` across horizontal and vertical addressing modes. It locks in encoding bytes, alias normalization, SME feature gating, `<unknown>` behavior without SME, and re-disassembly stability. Study note: this file is the 32-bit midpoint of the `st1{h,w,d,q}` family, useful for comparing how lane-offset bounds and address scale track element size.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/str-diagnostics.s`
Negative test for SME `str za[...]` matrix-row store syntax. It validates that only bare `za` is accepted as the matrix operand, selector registers stay in `w12-w15`, selector offsets are `[0,15]`, memory operands are base-only or `#imm, mul vl`, and the selector offset must match the `mul vl` immediate or the instruction is flagged unpredictable. The mismatch case is especially important integration coverage because it checks semantic coupling between two operands, not just local parsing.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/str.s`
Positive encoding/disassembly test for SME `str` of ZA slices. Important symbols are the `za[wN, imm]` selector, optional `[xBase, #imm, mul vl]` addressing, and the standard MC/objdump/feature-gating RUN matrix; the encoded immediates mirror the selector offset, including base-only aliases like `[x0]`. Study note: this file documents the `mul vl` addressing contract that the diagnostics file enforces.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/streaming-mode-neon-fp16.s`
Feature-interaction test for scalar FP16 instructions while targeting streaming mode. With `-mattr=+sme,+fullfp16`, it expects normal encodings for `fmulx`, `frecps`, `frsqrts`, `frecpe`, `frecpx`, and `frsqrte`; without Neon it expects `instruction requires: fullfp16`. Integration role is proving that streaming mode does not block these scalar FP16 forms when the necessary FP16 feature is enabled.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/streaming-mode-neon-negative.s`
Negative streaming-mode test ensuring ordinary Neon-only operations stay illegal when Neon is disabled under SME. It covers scalar/vector examples (`fabd`, `bfcvtn`) and indexed lane extraction instructions (`smov`/`umov`) with non-zero indices, all expected to fail with Neon-related diagnostics. Study note: despite the comments about streaming-mode restrictions, the observable contract here is purely feature gating through `-mattr=+sme,-neon`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/streaming-sve-feature.s`
Very small feature probe showing that `+sme` alone still assembles a Neon `add v0.8b, ...`, while `+sme,-neon` rejects it. Its purpose is to pin LLVM’s feature model: streaming mode does not implicitly disable Neon unless Neon is explicitly removed. Risk is semantic confusion because the comment references “targeting streaming mode” broadly, but the actual tested lever is the `-neon` attribute.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/sumopa-32.s`
Positive test for SME `sumopa` accumulating 8-bit sources into `za?.s`. It fixes encodings, disassembly, SME gating, and unknown decoding without SME; legal operands are `za0-za3.s`, two `/m` predicates, and `z?.b` sources. Integration role is one quadrant of the outer-product instruction family; study note: the `.s` destination implies byte sources and base `+sme`, unlike the `.d` variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/sumopa-64.s`
Positive test for `sumopa` into `za?.d` using halfword sources. Key configuration is `-mattr=+sme-i16i64`, and legal destinations expand to `za0-za7.d`; otherwise the test structure mirrors the 32-bit file. This distinguishes the extension-specific 16x16->64 accumulation path from baseline SME coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/sumopa-diagnostics.s`
Negative operand test for both `sumopa` widths. It checks destination tile range by width (`za0-za3.s`, `za0-za7.d`), restricted predicates `p0-p7/m`, rejection of `/z`, and source element-width compatibility (`.b` for `.s`, `.h` for `.d`). Integration role is semantic validation for the signed outer-product accumulate instruction; risk is duplicated logic across `sumopa/sumops/umopa/umops/usmopa/usmops` families.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/sumops-32.s`
Positive encoding/disassembly coverage for `sumops` into `za?.s`. It is structurally parallel to `sumopa-32.s` but with different opcode bytes, so it distinguishes the “sumops” opcode from “sumopa” while keeping the same operand grammar and SME feature requirement. Useful study comparison: only the opcode field changes, not the operand contract.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/sumops-64.s`
Positive test for `sumops` into `za?.d` under `+sme-i16i64`. It locks the 64-bit encodings, disassembly spelling, feature gate, and unknown fallback when SME is missing. Integration role is the 16-bit-source/64-bit-destination sibling of `sumops-32.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/sumops-diagnostics.s`
Negative validation suite for `sumops`, mirroring `sumopa-diagnostics.s`. It verifies tile-range limits, `/m` predicate-only usage, restricted predicate register class, and element-width matching between destination and source Z registers. Because the expected diagnostics are mostly identical to `sumopa`, this file mainly protects mnemonic-to-validator wiring.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/system-regs-diagnostics.s`
Negative test for SME system register accesses and SVCR pseudo-immediates. It ensures read-only registers (`ID_AA64SMFR0_EL1`, `SMIDR_EL1`) are rejected by `msr`, and that `msr SVCRSM/SVCRZA/SVCRSMZA, #imm` accepts only `0` or `1`. Integration role is system-register operand validation rather than encoding coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/system-regs-mpam.s`
Positive/negative mixed test for `MPAMSM_EL1`, which requires both `+sme` and `+mpam`. It checks readable and writable encodings, verifies failure if either feature is absent, and confirms objdump prints raw `S3_...` names as `<unknown>` when the required feature set is missing at disassembly time. Study note: this is a good example of cross-extension system register gating beyond plain SME.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/system-regs.s`
Main encoding/disassembly test for SME-visible system registers and SVCR pseudo-operations. It covers `mrs/msr` for SMCR/SMPRI/SMPRIMAP/SMIDR/TPIDR2/SVCR-related names plus the `msr SVCR* , #0/#1` aliases that disassemble as `smstart`/`smstop`; without SME the raw `S3_*` forms appear. Integration role is ABI/tooling relevant because it fixes textual names, encodings, and alias spellings for privileged register access.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/uclamp-diagnostics.s`
Negative test for `uclamp` operand typing and MOVPRFX hazards. It rejects mixed element widths across the three Z operands and checks the assembler’s special unpredictable diagnostic when `uclamp` follows a predicated `movprfx`. That second case is valuable because it captures instruction-pair semantics, not just standalone syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/uclamp.s`
Positive test for `uclamp` across `.b/.h/.s/.d` element widths, plus allowed interaction with unpredicated `movprfx`. Standard RUN lines validate encoding, SME gating, `<unknown>` disassembly without SME, and round-trip stability; the `movprfx z23, z27` sequences document the legal fusion pattern that contrasts with the diagnostics file. Integration role is standalone arithmetic/permute coverage within SME’s Z-register instruction subset.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/umopa-32.s`
Positive encoding test for unsigned outer-product accumulate `umopa` into `za?.s`. Like `sumopa-32.s`, it uses baseline `+sme`, `/m` predicates, and byte sources, but fixes a distinct opcode class for unsigned multiplication semantics. Study note: this and the signed/mixed-sign variants together map the SME outer-product opcode matrix.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/umopa-64.s`
Positive `umopa` test for `.d` destinations under `+sme-i16i64`. Legal destinations expand to `za0-za7.d` and sources become halfword Z registers; all other RUN-line behavior matches the family pattern. Integration role is extension-gated unsigned accumulation coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/umopa-diagnostics.s`
Negative validator for `umopa`. It checks tile-range limits, restricted `/m` predicates, and source-width compatibility; compared with `sumopa-diagnostics.s`, one notable detail is the first bad-width case expects generic `invalid operand for instruction` instead of `invalid element width`, so exact diagnostic wording differs by mnemonic/parser path. Risk is brittle dependence on those wording differences.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/umops-32.s`
Positive MC test for `umops` into `za?.s`. It locks opcode bytes, accepted operand grammar, and SME gating exactly as in the other 32-bit outer-product files. Integration role is the unsigned non-accumulate/sibling opcode coverage for byte-source outer products.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/umops-64.s`
Positive `umops` coverage for `.d` destinations with `+sme-i16i64`. It establishes the 64-bit encoding table, disassembly spelling, and feature requirements for halfword-source unsigned outer products. Study note: operand legality is unchanged from `umopa-64.s`; only opcode selection differs.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/umops-diagnostics.s`
Negative diagnostics file for `umops`, parallel to `umopa-diagnostics.s`. It validates tile ranges, predicates, `/m`-only qualifiers, and bad source element widths, again with a mixture of generic and specific diagnostic text. Its integration value is mostly regression protection against mnemonic-specific validator regressions.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/usmopa-32.s`
Positive encoding/disassembly test for mixed-sign outer-product accumulate `usmopa` into `za?.s`. It uses baseline SME, byte Z-register sources, and the standard predicate/destination grammar, but with another distinct opcode family. Study note: “usm” indicates unsigned-by-signed mixing, so this file rounds out signedness coverage for 32-bit destinations.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/usmopa-64.s`
Positive `usmopa` test for `.d` destinations under `+sme-i16i64`. It mirrors the 32-bit file structurally while moving to halfword sources and the extended tile range `za0-za7.d`. Integration role is mixed-sign 16-bit outer-product accumulation coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/usmopa-diagnostics.s`
Negative validation suite for `usmopa`. It checks destination tile bounds, restricted `/m` predicates, and required source widths, all with line-exact `FileCheck` diagnostics. Compared with `umopa`, all bad-width cases here normalize to `invalid element width`, so this file also documents subtle diagnostic-path differences inside similar instruction families.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/usmops-32.s`
Positive assembler test for `usmops` into `za?.s`. It follows the same family template as `usmopa-32.s` but with non-accumulate opcode bytes, enforcing encoding and disassembly stability under `+sme`. Study note: these repetitive family files are effectively opcode tables encoded as tests.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/usmops-64.s`
Positive `usmops` test for `.d` destinations with `+sme-i16i64`. It captures the halfword-source mixed-sign opcode encodings and disassembly while preserving the same operand constraints as the related `usmopa` file. Integration role is the final 64-bit member of the mixed-sign outer-product family in this subset.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/usmops-diagnostics.s`
Negative diagnostics for `usmops`. It covers tile-range violations, invalid restricted predicates, bad `/z` qualifiers, and invalid source element widths; expected diagnostics match the `usmopa` style more closely than the `umopa/umops` style. Risk is high duplication, but that duplication is intentional to pin per-mnemonic behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/zero-diagnostics.s`
Negative/warning test for the SME `zero` tile-list instruction. It checks non-fatal warnings for non-ascending or duplicate tile lists, then hard failures for mismatched size suffixes, missing `}`, excessive list length, invalid tile classes (`za0h.b`, `za15.q`, etc.), and unsupported element widths. Integration role is list-parser and alias validator coverage; study note: this file shows `zero` has richer structural validation than most single-instruction tests.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/zero.s`
Positive encoding and alias test for `zero`. It demonstrates that the instruction encodes a bitmask over ZA tiles and that many list spellings canonicalize to shorter aliases (`zero {za}`, `zero {za0.h}`, `zero {za0.s}`, etc.); several `.d` lists normalize to `.h` or `.s` aliases because they represent the same mask. This is especially ABI/tooling relevant because it fixes assembler canonicalization and objdump pretty-print behavior, with the main risk being surprising alias rewrites that can break tests after printer changes.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/add-diagnostics.s`
Negative SME2 test for ZA-tile `add` forms. It validates index-offset range `[0,7]`, selector register range `w8-w11`, matrix operand suffix expectations (notably `.d` in the checked forms), vector grouping requirements (`vgx2` vs `vgx4`), strict consecutive/aligned vector-list rules, and tied-operand equality for register-list destination forms. Integration role is complex operand-shape coverage for SME2 tile arithmetic; it is the densest parser test in this subset and a likely hotspot for breakage when operand grammar or diagnostics are refactored.
