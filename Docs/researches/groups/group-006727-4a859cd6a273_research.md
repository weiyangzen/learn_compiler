## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/zero-diagnostics.s`
- Purpose: negative MC test for SME2.1 `zero za.d` parsing/validation.
- Key coverage: rejects bad immediate forms (`8`, `-1`, malformed ranges), wrong select register (`w7`, `w12` instead of `w8`-`w11`), and wrong ZA suffix (`za.s` when `.d` is required).
- Integration role: drives assembler diagnostic text stability with `not llvm-mc ... | FileCheck`.
- Risks/study notes: error strings are very specific, so backend wording changes will break this test even if behavior is still correct.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/zero.s`
- Purpose: positive encode/decode coverage for SME2.1 `zero za.d` forms.
- Key symbols/config: uses `CHECK-INST`, `CHECK-ENCODING`, `CHECK-ERROR`, `CHECK-UNKNOWN`; tests plain range forms (`0:1`, `0:3`, etc.) plus scalar-index and `vgx2`/`vgx4` forms; round-trips through `llvm-mc` and `llvm-objdump`.
- Dependencies: requires `+sme2p1`; absence must produce “instruction requires: sme2p1”.
- Risks/study notes: this file is effectively the visible contract for operand encodings and unknown-disassembly behavior when the feature bit is disabled.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bfmop4as-non-widening-diagnostics.s`
- Purpose: negative tests for non-widening `bfmop4a`/`bfmop4s`.
- Key coverage: validates ZA tile kind (`za[0-3].h` only here), restricted even-register domains for source vectors, and 2-vector list shape/range for both left and right operands.
- Dependencies: assembled with `+sme-mop4,+sme-b16b16`.
- Risks/study notes: many cases differ only by register class/range, so this file documents operand-class rules more than instruction semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bfmop4as-non-widening.s`
- Purpose: positive encoding/disassembly test for non-widening `bfmop4a` and `bfmop4s`.
- Key symbols/config: covers single-vector, single+list, list+single, and list+list forms; verifies `za?.h` destinations and exact bytes; checks missing-feature failure text includes both `sme-b16b16` and `sme-mop4`.
- Integration role: ensures assembler, disassembler, and re-encoder agree on all operand forms.
- Risks/study notes: any operand pretty-print normalization change must still match the explicit `CHECK-INST` brace formatting.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bfmop4as-widening-diagnostics.s`
- Purpose: negative tests for widening `bfmop4a`/`bfmop4s`.
- Key coverage: destination must be `za[0-3].s`; sources remain half-precision restricted even-register operands or 2-register lists; catches mismatched suffixes and wrong list ranges.
- Dependencies: only `+sme-mop4` is required here.
- Risks/study notes: this file distinguishes widening from non-widening primarily through destination tile shape, which is easy to regress in operand matcher tables.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bfmop4as-widening.s`
- Purpose: positive encode/decode coverage for widening `bfmop4a`/`bfmop4s`.
- Key coverage: exercises all four operand-layout variants with `za?.s` destinations and half-precision sources; verifies feature gating on `sme-mop4`.
- Integration role: canonical backend acceptance test for these widening BFMOP4 encodings.
- Risks/study notes: the bit-pattern comments make it useful for mapping opcode field differences between `a` and `s` variants.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bftmopa-diagnostics.s`
- Purpose: negative tests for `bftmopa`.
- Key coverage: validates destination ZA kind/range, 2-register list form, restricted ZK lane-register bank (`z20..z23` or `z28..z31`), lane immediate `[0,3]`, and element-width consistency.
- Dependencies: `+sme-tmop,+sme-b16b16`.
- Risks/study notes: this is a good study file for TMOP-style fourth-operand lane semantics and ZK restrictions.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bftmopa.s`
- Purpose: positive test for non-widening and widening `bftmopa`.
- Key symbols/config: splits coverage into non-widening `za?.h` and widening `za?.s`; checks instruction bytes, feature gating, objdump rendering, and re-encoding.
- Integration role: validates TMOP instruction encoding across both accumulation widths.
- Risks/study notes: compare this with `ftmopa.s` to see the common TMOP operand skeleton reused across element types.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/directive-arch-negative.s`
- Purpose: verifies `.arch ... +feature` followed by `.arch ... +nofeature` actually disables SME2p2/TMOP/MOP4 instructions.
- Key coverage: uses one representative instruction each for `sme2p2`, `sme-tmop`, and `sme-mop4`.
- Integration role: tests assembler feature-state transitions driven by `.arch`.
- Risks/study notes: failure mode is diagnostic-based, so this guards parser state rather than encoding logic.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/directive-arch.s`
- Purpose: positive `.arch` directive enablement test.
- Key coverage: enabling `sme2p2`, `sme-tmop`, and `sme-mop4` should allow representative instructions to assemble and print canonically.
- Integration role: complements the negative `.arch` test by proving feature activation works, not just deactivation.
- Risks/study notes: very small file, but important because feature plumbing bugs often show up first in directive handling.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/directive-arch_extension-negative.s`
- Purpose: negative test for `.arch_extension` enable/disable sequencing.
- Key coverage: `sme2p2`, `sme-tmop`, and `sme-mop4` are explicitly turned on then off, and use must fail afterward.
- Integration role: validates extension-state mutation separate from `.arch` and `.cpu`.
- Risks/study notes: this is mainly parser state coverage; instruction choice is incidental.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/directive-arch_extension.s`
- Purpose: positive `.arch_extension` feature-enablement test.
- Key coverage: proves individual extension directives unlock representative instructions across SME2p2/TMOP/MOP4.
- Integration role: ensures the assembler’s extension parser feeds the same target-feature machinery as command-line `-mattr`.
- Risks/study notes: canonical printing uses normalized brace spacing, which also lightly exercises disassembly formatting.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/directive-cpu-negative.s`
- Purpose: negative `.cpu` feature-toggle test.
- Key coverage: `.cpu generic+feature` then `.cpu generic+nofeature` must forbid one instruction per feature family.
- Integration role: validates CPU-string feature state reset behavior.
- Risks/study notes: useful to compare with `.arch`/`.arch_extension` to confirm all three control surfaces are covered.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/directive-cpu.s`
- Purpose: positive `.cpu` feature-enablement test.
- Key coverage: `generic+sme2p2`, `generic+sme-tmop`, and `generic+sme-mop4` must assemble representative instructions.
- Integration role: minimal smoke test for CPU-string feature parsing.
- Risks/study notes: if feature aliases change, this file is one of the first places likely to fail.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4a-fp8-fp16-widening-diagnostics.s`
- Purpose: negative tests for widening FP8-to-FP16 `fmop4a`.
- Key coverage: destination must be half-precision ZA, sources are FP8 even-register operands/lists split across low (`z0..z14`) and high (`z16..z30`) banks; rejects malformed lists and suffix mismatches.
- Dependencies: `+sme-mop4,+sme-f8f16`.
- Risks/study notes: this file is a good reference for the operand matcher’s FP8 list-shape constraints.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4a-fp8-fp16-widening.s`
- Purpose: positive encode/decode test for FP8-to-FP16 widening `fmop4a`.
- Key symbols/config: covers scalar/list permutations, exact encodings, missing-feature diagnostics mentioning both `sme-f8f16` and `sme-mop4`, and round-trip disassembly.
- Integration role: visible contract for this specific FP8 widening encoding family.
- Risks/study notes: only `fmop4a` is present here, so `a`/`s` opcode differences must be inferred by comparison with other files.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4a-fp8-fp32-widening-diagnostics.s`
- Purpose: negative tests for FP8-to-FP32 widening `fmop4a`.
- Key coverage: same operand-shape rules as the FP8-to-FP16 file, but destination tile must be `za?.s`; catches bad tile range, bad source bank, bad list length, and suffix mismatches.
- Dependencies: `+sme-mop4,+sme-f8f32`.
- Risks/study notes: useful for separating destination-width validation from source-element validation.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4a-fp8-fp32-widening.s`
- Purpose: positive encoding test for FP8-to-FP32 widening `fmop4a`.
- Key coverage: all four operand-layout forms, exact bytes, feature-gated diagnostics, unknown-disassembly when `-sme-mop4`, and re-encoding.
- Integration role: establishes canonical printing for FP8 source operands with `za?.s` accumulation.
- Risks/study notes: compare byte patterns with the FP8-to-FP16 file to isolate destination-width opcode fields.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp16-fp32-widening-diagnostics.s`
- Purpose: negative tests for widening FP16-to-FP32 `fmop4a` and `fmop4s`.
- Key coverage: destination must be `za?.s`, source operands/lists must be even half-precision registers in the right banks, and vector lists must be exactly 2 consecutive vectors.
- Dependencies: assembled with `+sme-mop4`.
- Risks/study notes: diagnostic text is slightly less specific in a few lines (“invalid matrix operand”), so matcher behavior may be broader than the explicit comments imply.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp16-fp32-widening.s`
- Purpose: positive encode/decode coverage for widening `fmop4a` and `fmop4s` from FP16 sources to FP32 ZA.
- Key symbols/config: verifies all operand-layout variants, exact encodings, missing-feature handling, and canonical disassembly formatting.
- Integration role: main positive MC coverage for FP16 widening MOP4 float ops.
- Risks/study notes: bit comments make the `a` vs `s` opcode delta easy to inspect.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp16-non-widening-diagnostics.s`
- Purpose: negative tests for non-widening FP16 `fmop4a`/`fmop4s`.
- Key coverage: destination must be `za?.h`, source restrictions mirror the widening family, and list operands must stay in the correct low/high banks.
- Dependencies: `+sme-mop4,+sme-f16f16`.
- Risks/study notes: this complements the widening file mainly by changing the allowed ZA shape and required feature set.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp16-non-widening.s`
- Purpose: positive encoding test for non-widening FP16 `fmop4a`/`fmop4s`.
- Key coverage: all four operand organizations, `za?.h` destinations, explicit encodings, and feature requirement text `sme-f16f16 sme-mop4`.
- Integration role: ensures non-widening FP16 paths survive both assembly and objdump round-trips.
- Risks/study notes: compare with the BFMOP4 non-widening file to see the same structural operand rules applied to a different opcode space.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp32-non-widening-diagnostics.s`
- Purpose: negative tests for non-widening FP32 `fmop4a`/`fmop4s`.
- Key coverage: validates `za?.s` destination range, restricted even `z?.s` source banks, exact 2-vector lists, and rejection of malformed or wrong-width operands.
- Dependencies: `+sme-mop4`.
- Risks/study notes: this is one of the clearer files for seeing the generic MOP4 vector-list rules without extra feature qualifiers.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp32-non-widening.s`
- Purpose: positive encode/decode coverage for non-widening FP32 `fmop4a`/`fmop4s`.
- Key coverage: exercises representative low/mid/high register combinations across single and list forms; verifies feature gating and disassembly round-trip.
- Integration role: canonical MC test for FP32 non-widening floating MOP4 instructions.
- Risks/study notes: byte patterns start with `0x80`, contrasting with FP16 files that start with `0x81`, which helps spot element-width field placement.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp64-non-widening-diagnostics.s`
- Purpose: negative tests for non-widening FP64 `fmop4a`/`fmop4s`.
- Key coverage: destination tile is `za?.d`, source operands are restricted even `z?.d` low/high banks, and invalid `.s`/`.d` crossovers are rejected.
- Dependencies: `+sme-mop4,+sme-f64f64`.
- Risks/study notes: unlike smaller widths, this file also shows valid tile range expands to `za0`-`za7` for `.d`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp64-non-widening.s`
- Purpose: positive encode/decode test for FP64 non-widening `fmop4a`/`fmop4s`.
- Key symbols/config: covers `za?.d` destinations, single/list permutations, exact encoding bytes, and missing-feature diagnostics that mention `sme-f64f64`.
- Integration role: top-width floating MOP4 coverage in the MC suite.
- Risks/study notes: compare with integer 64-bit `smop4*`/`sumop4*` files to separate floating and integer opcode bands.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmul-diagnostics.s`
- Purpose: negative tests for SME2.2 multi-vector `fmul`.
- Key coverage: rejects mismatched element widths across destination/source operands, non-consecutive or wrongly aligned vector lists, invalid 2-reg vs 4-reg list sizes, and restricted scalar third operands outside `z0..z15`.
- Dependencies: `+sme2p2`.
- Risks/study notes: this file documents two different structural families: list/list/scalar and list/list/list, each in 2-register and 4-register variants.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmul.s`
- Purpose: positive encode/decode coverage for SME2.2 multi-vector `fmul`.
- Key symbols/config: systematically covers 16/32/64-bit elements, 2-register and 4-register group sizes, and scalar-third vs vector-list-third forms; checks exact bytes and unknown-disassembly without `sme2p2`.
- Integration role: broad functional smoke test for one of the new SME2.2 arithmetic forms.
- Risks/study notes: because it is matrix-like and exhaustive, this file is a strong reference for encoded field positions tied to element width and vector-count mode.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/ftmopa-diagnostics.s`
- Purpose: negative tests for floating TMOP `ftmopa`.
- Key coverage: validates ZA range/type across multiple precision modes, 2-vector list structure, ZK lane-register bank, lane immediate range, and matching element widths between list/register operands.
- Dependencies: `+sme-tmop,+sme-f8f32,+sme-f8f16,+sme-f16f16`.
- Risks/study notes: this file exposes that `ftmopa` multiplexes several precision families under one mnemonic, so diagnostics are a major part of the contract.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/ftmopa.s`
- Purpose: positive encoding test for `ftmopa` across four precision modes.
- Key coverage: 2-way FP8->FP16, 2-way FP16->FP32, 4-way FP8->FP32, and non-widening FP16/FP32 cases; each checks encoding, required features, disassembly, and re-encoding.
- Integration role: central MC validation for floating TMOP opcode selection by element type and accumulation width.
- Risks/study notes: this is the best single file here for understanding how the same operand skeleton maps onto multiple feature combinations.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4a-16to32.s`
- Purpose: positive encoding test for signed integer widening `smop4a` from 16-bit inputs to 32-bit accumulation.
- Key coverage: single/list permutations with `za?.s`, low-bank first sources and high-bank second sources, exact bytes, and `sme-mop4` gating.
- Integration role: integer counterpart to FP widening MOP4 tests.
- Risks/study notes: compare with `smop4s-16to32.s` to isolate `a` vs `s` opcode-bit differences.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4a-64.s`
- Purpose: positive test for signed integer widening `smop4a` to 64-bit accumulation.
- Key symbols/config: requires `+sme-mop4,+sme-i16i64`; uses `za?.d` and half-precision source operands/lists; verifies exact encodings and unknown disassembly without MOP4.
- Integration role: confirms 64-bit integer accumulation variant is separately feature-gated.
- Risks/study notes: this file is also a concrete reference for `za0`-`za7` availability on `.d` destinations.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4a-8to32.s`
- Purpose: positive encoding coverage for signed integer widening `smop4a` from 8-bit inputs to 32-bit accumulation.
- Key coverage: uses byte sources with all four operand-layout variants and `za?.s` destinations.
- Integration role: complements the 16->32 file by validating the byte-source opcode band.
- Risks/study notes: the encoded bytes differ from `sumop4a-32.s` mainly in signedness/opcode fields, making cross-file comparison useful.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4a-diagnostics.s`
- Purpose: negative tests for `smop4a`.
- Key coverage: rejects bad ZA tile ranges, invalid first/second source bank placement, bad vector-list bank/range, and wrong element suffix combinations for `.s` and `.d` destinations.
- Dependencies: `+sme-mop4,+sme-i16i64`.
- Risks/study notes: small but high-signal summary of the operand matcher rules for the signed MOP4A family.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4s-16to32.s`
- Purpose: positive encoding test for signed integer widening `smop4s` from 16-bit inputs to 32-bit accumulation.
- Key coverage: mirrors the `smop4a` layout matrix but for the `s` opcode variant.
- Integration role: ensures both signed MOP4 opcode flavors are represented for 16->32 widening.
- Risks/study notes: differences from `smop4a-16to32.s` are mostly opcode bits, so paired reading is useful.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4s-64.s`
- Purpose: positive encoding test for signed integer widening `smop4s` to 64-bit accumulation.
- Key coverage: `za?.d` destinations, half-precision sources, all operand organizations, explicit bytes, and feature gating with `sme-i16i64`.
- Integration role: completes signed MOP4S coverage across both accumulation widths.
- Risks/study notes: good companion to `sumop4s-64.s` for signed vs unsigned opcode comparison.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4s-8to32.s`
- Purpose: positive encoding test for signed integer widening `smop4s` from byte inputs to 32-bit accumulation.
- Key coverage: same structural matrix as other MOP4 files, but byte-source `s` variant.
- Integration role: verifies byte-source signed accumulation path in assembler/disassembler.
- Risks/study notes: the file is intentionally repetitive; that repetition guards many operand-printing and field-placement combinations.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4s-diagnostics.s`
- Purpose: negative tests for `smop4s`.
- Key coverage: same categories as `smop4a-diagnostics.s` but for the `s` mnemonic: invalid tile range, invalid low/high source banks, invalid vector lists, and type-suffix mismatches.
- Dependencies: `+sme-mop4,+sme-i16i64`.
- Risks/study notes: this file exists partly to prove the matcher rules are shared across `a` and `s` variants, not accidentally specialized.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/stmopa-diagnostics.s`
- Purpose: negative tests for signed TMOP accumulate `stmopa`.
- Key coverage: invalid ZA range, misaligned 2-vector lists, invalid ZK lane register bank, lane-immediate overflow, and invalid destination/type suffix combinations.
- Dependencies: `+sme-tmop`.
- Risks/study notes: the file shows `stmopa` accepts byte and halfword source flavors but only `za?.s` destinations.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/stmopa.s`
- Purpose: positive encode/decode coverage for `stmopa`.
- Key coverage: byte-source and halfword-source forms, `za?.s` destinations, exact encoding bytes, feature gating, and round-trip disassembly.
- Integration role: signed TMOP accumulator smoke test.
- Risks/study notes: compare with `sutmopa.s` to isolate signed-vs-unsigned opcode fields while operand structure stays fixed.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/sumop4a-32.s`
- Purpose: positive encoding test for unsigned integer widening `sumop4a` from byte inputs to 32-bit accumulation.
- Key coverage: all four single/list operand organizations, exact encodings, and `sme-mop4` feature requirement.
- Integration role: unsigned counterpart to `smop4a-8to32.s`.
- Risks/study notes: useful for signed/unsigned opcode comparison because operand domains are otherwise identical.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/sumop4a-64.s`
- Purpose: positive encoding test for unsigned integer widening `sumop4a` to 64-bit accumulation.
- Key coverage: `za?.d` destinations, halfword sources, all scalar/list permutations, and `sme-i16i64` feature gating.
- Integration role: 64-bit unsigned accumulation coverage for MOP4A.
- Risks/study notes: paired with `smop4a-64.s`, this shows how unsigned/signed variants share operand rules but differ in opcode class.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/sumop4a-diagnostics.s`
- Purpose: negative tests for `sumop4a`.
- Key coverage: invalid tile range, low-bank/high-bank source placement, vector-list structure, and wrong source element suffixes for `.s` vs `.d` destinations.
- Dependencies: `+sme-mop4,+sme-i16i64`.
- Risks/study notes: concise reference for unsigned MOP4A operand restrictions; largely mirrors the signed diagnostic file.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/sumop4s-32.s`
- Purpose: positive encoding test for unsigned integer widening `sumop4s` from byte inputs to 32-bit accumulation.
- Key coverage: all four operand-layout forms, exact bytes, feature gating, objdump round-trip.
- Integration role: unsigned MOP4S byte-source coverage.
- Risks/study notes: compare with `sumop4a-32.s` for the opcode delta between `a` and `s`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/sumop4s-64.s`
- Purpose: positive encoding test for unsigned integer widening `sumop4s` to 64-bit accumulation.
- Key coverage: `za?.d` destinations, halfword sources/lists, `sme-i16i64` gating, encoding bytes, and disassembly.
- Integration role: top-width unsigned MOP4S coverage.
- Risks/study notes: one of the clearer files for seeing `.d` destination tile range expansion in unsigned integer families.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/sumop4s-diagnostics.s`
- Purpose: negative tests for `sumop4s`.
- Key coverage: invalid tile range, invalid low/high source bank placement, bad vector-list ranges, and invalid element suffix combinations.
- Dependencies: `+sme-mop4,+sme-i16i64`.
- Risks/study notes: structurally identical to `sumop4a-diagnostics.s`; mainly guards mnemonic-specific matcher routing.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/sutmopa-diagnostics.s`
- Purpose: negative tests for unsigned TMOP `sutmopa`.
- Key coverage: invalid ZA range, invalid 2-vector list alignment, invalid ZK bank, lane immediate overflow, and wrong ZA/source suffix combinations.
- Dependencies: `+sme-tmop`.
- Risks/study notes: compared with `stmopa-diagnostics.s`, this confirms signedness changes opcode behavior but not the broad operand-shape rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/sutmopa.s`
- Purpose: positive encoding/disassembly test for unsigned TMOP `sutmopa`.
- Key coverage: representative byte-source cases with `za?.s`, exact encodings, missing-feature diagnostics, and re-encoding through disassembly.
- Integration role: unsigned TMOP smoke test complementing `stmopa.s`.
- Risks/study notes: small file, so regression coverage is representative rather than exhaustive; its value is mostly feature gating and opcode identity.
