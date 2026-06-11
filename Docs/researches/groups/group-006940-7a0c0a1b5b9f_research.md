## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfmm.s`
Purpose: MC/objdump coverage for SiFive matrix/micro-tile related RVV instructions, plus aliasing through `vsetvli` encodings that decode as `sf.vsettnt`. It validates both assembly-to-bytes and bytes-to-disassembly across `riscv32`/`riscv64`, and checks missing-feature diagnostics.
Important symbols/configuration: Requires `+xsfmmbase` for non-arithmetic ops and selectively `+xsfmm32a32f`, `+xsfmm32a8i`, `+xsfmm32a8f`, `+xsfmm64a64f` for arithmetic families. Covered mnemonics include `sf.vsettnt`, `sf.vsettn/m/k`, `sf.vlte*`, `sf.vste*`, `sf.vtmv.*`, `sf.mm.*`, `sf.vtzero.t`, plus baseline `vsetvl/vsetvli`.
Dependencies/integration: Depends on LLVM RISCV assembler feature gating, instruction aliases, encoding tables, and disassembler pretty-printing. It integrates several custom extension families in one file, so regressions in feature predicates or alias decode paths show up here.
Risks/study notes: The file mixes true custom mnemonics with raw `vsetvli` immediates that must redisassemble as custom aliases, so alias policy is a key study point. Error strings are extension-specific and descriptive; changing wording or predicate grouping will break tests.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvcp-invalid.s`
Purpose: Negative tests for SiFive custom vector coprocessor instructions that forbid destination/source register-group overlap.
Important symbols/configuration: Uses `--mattr=+v,+xsfvcp`; exercises `sf.vc.v.vvw`, `sf.vc.v.xvw`, `sf.vc.v.ivw`, `sf.vc.v.fvw` with overlapping `vd`/source groups.
Dependencies/integration: Relies on assembler operand validation after feature enablement. Confirms overlap checking for widening/coproc vector forms rather than feature gating.
Risks/study notes: The exact column (`:18`) is asserted, so operand parsing layout matters. Good reference for where LLVM enforces vector register-group alias rules on custom instructions.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvcp.s`
Purpose: Positive assembly/disassembly/feature-gate coverage for the SiFive custom vector coprocessor interface instruction family.
Important symbols/configuration: Enabled with `+v,+xsfvcp`; covers scalar/control forms (`sf.vc.x`, `sf.vc.i`), vector-source forms (`sf.vc.vv`, `sf.vc.xv`, `sf.vc.iv`, `sf.vc.fv`), vector-destination variants (`sf.vc.vvv`, `sf.vc.vvw`, and `sf.vc.v.*` families). Immediate fields are shown in canonical decimal disassembly.
Dependencies/integration: Exercises LLVM MC encoding tables, objdump disassembly, and missing-extension diagnostics for `XSfvcp`. Also checks both 32- and 64-bit triples for identical instruction behavior.
Risks/study notes: Naming is dense: plain `sf.vc.*` and `sf.vc.v.*` are distinct opcode groups. Useful for studying how custom opcodes encode scalar immediates, GPR/FPR operands, and vector group outputs.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvfnrclip.s`
Purpose: Tests SiFive ranged FP32-to-int8 clip instructions.
Important symbols/configuration: Requires `+v,+xsfvfnrclipxfqf`; covers unsigned/signed forms `sf.vfnrclip.xu.f.qf` and `sf.vfnrclip.x.f.qf`, each masked and unmasked. Encodings differ by mask bit and signedness opcode.
Dependencies/integration: Depends on RISCV vector mask operand handling and extension predicate `XSfvfnrclipxfqf`. Only `riscv64` is exercised here.
Risks/study notes: Masked forms disassemble without repeating `v0.t` in `CHECK-INST`, so the mnemonic canonicalization is intentionally minimal. Study the mask-bit differences in bytes to understand LLVM’s custom masked-op formatting.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvfwmacc-invalid.s`
Purpose: Negative overlap tests for SiFive `sf.vfwmacc.4x4x4`.
Important symbols/configuration: Uses `+v,+xsfvfwmaccqqq`; checks overlap of `vd` with `vs1` and with `vs2`.
Dependencies/integration: Validates assembler register-group conflict logic for this matrix MAC instruction.
Risks/study notes: Small but important guardrail: positive encoding coverage elsewhere would miss illegal operand aliasing without this file.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvfwmacc.s`
Purpose: Positive encoding/disassembly/feature-gating for SiFive 4x4 FP widening matrix MAC.
Important symbols/configuration: Requires `+v,+xsfvfwmaccqqq`; tests `sf.vfwmacc.4x4x4` with `vd=v8` and `vd=v0` to confirm legal destinations and distinct encodings.
Dependencies/integration: Covers custom opcode lowering plus disassembler round-trip for `XSfvfwmaccqqq`.
Risks/study notes: Pair with the invalid file to see the exact legal/illegal overlap boundary. The test shows `v0` is legal as destination here when not used as mask.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvqmacc-invalid.s`
Purpose: Negative overlap coverage for SiFive int8 matrix multiply-accumulate families.
Important symbols/configuration: Uses `+v,+xsfvqmaccqoq,+xsfvqmaccdod`; checks `sf.vqmaccu`, `sf.vqmacc`, `sf.vqmaccus`, `sf.vqmaccsu` in both `2x8x2` and `4x8x4` shapes, with overlaps against `vs1` and `vs2`.
Dependencies/integration: Exercises operand validation independent of encoding correctness.
Risks/study notes: The shape suffix controls vector group sizing, so overlap rules are shape-sensitive; this file samples both.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvqmacc.s`
Purpose: Positive tests for SiFive int8 matrix MAC instructions in two geometry families.
Important symbols/configuration: Enabled with `+v,+xsfvqmaccqoq,+xsfvqmaccdod`; covers signed/unsigned combinations for `2x8x2` (`dod`) and `4x8x4` (`qoq`) plus a `v0` destination case.
Dependencies/integration: Verifies extension-specific gating messages differ by instruction shape: `XSfvqmaccdod` vs `XSfvqmaccqoq`.
Risks/study notes: Good reference for how one mnemonic family is split across two feature bits. The opcode high nibble changes systematically with signedness.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvabd-invalid.s`
Purpose: Negative overlap tests for `Zvabd` widening absolute-difference instructions.
Important symbols/configuration: Uses `+zve64x,+experimental-zvabd`; checks `vwabda.vv` and `vwabdau.vv` with `vd` overlapping `vs1`.
Dependencies/integration: Validates generic vector register-group overlap logic for the experimental extension.
Risks/study notes: Column-specific diagnostics are asserted. Useful as a minimal example of widening destination group constraints.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvabd.s`
Purpose: Positive coverage for the Vector Absolute Difference extension.
Important symbols/configuration: Requires `+v,+experimental-zvabd`; covers `vabs.v`, signed/unsigned `vabd.vv`, and widening `vwabda/vwabdau`, masked and unmasked.
Dependencies/integration: Confirms assembler, disassembler, and feature gating for `Zvabd` on `riscv32`.
Risks/study notes: `vabs.v` lives in the same extension family as binary absolute-difference ops, so the file documents that grouping. Mask-bit differences are explicit in encoding bytes.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvbb-invalid.s`
Purpose: Negative overlap tests for `Zvbb` widening shift-left instructions.
Important symbols/configuration: Uses `+zve64x,+zvbb`; checks `vwsll.vv`, `.vx`, `.vi` with `vd` overlapping `vs2`.
Dependencies/integration: Covers operand validation for widening vector bit-manipulation ops.
Risks/study notes: This complements the positive `zvbb.s` file, which mostly tests opcode availability rather than illegal widening overlap.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvbb.s`
Purpose: Positive tests for vector basic bit-manipulation instructions.
Important symbols/configuration: Requires `+zve32x,+zvbb`; covers unary ops `vbrev.v`, `vclz.v`, `vcpop.v`, `vctz.v` and widening shifts `vwsll.vv/vx/vi`, all masked.
Dependencies/integration: Exercises `Zvbb` feature checks, encoding tables, and canonical disassembly on `riscv32`.
Risks/study notes: Only masked forms are sampled here, so it is primarily a mask-bit and opcode-family regression suite. `vwsll.vi` immediate `29` is a good example of encoded shift-immediate handling.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvbc.s`
Purpose: Positive coverage for vector carryless multiply instructions.
Important symbols/configuration: Tests both `+zve64x,+zvbc` and `+zve32x,+experimental-zvbc32e`; instructions are `vclmul.vv/vx` and `vclmulh.vv/vx`.
Dependencies/integration: Verifies that LLVM accepts either `Zvbc` or `Zvbc32e` and emits a shared diagnostic message mentioning both.
Risks/study notes: This is a compact study case for one instruction family being enabled by two related feature names with different minimum vector base requirements.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvdot4a8i-invalid.s`
Purpose: Negative mask-overlap tests for `Zvdot4a8i`.
Important symbols/configuration: Uses `+experimental-zvdot4a8i`; checks `vdot4a.vv` and `.vx` with `vd=v0` under `v0.t`.
Dependencies/integration: Confirms the assembler rejects destination overlap with the mask register, not just source overlap.
Risks/study notes: Good reference for a different class of vector hazard: mask aliasing rather than widening group conflicts.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvdot4a8i.s`
Purpose: Positive coverage for packed 8-bit 4-element dot-product vector instructions.
Important symbols/configuration: Requires `+experimental-zvdot4a8i`; covers signed/unsigned/mixed `vdot4a*` in `.vv` and `.vx` forms, masked and unmasked. Scalar operand examples use `s4`.
Dependencies/integration: Tests `Zvdot4a8i` gating, encoding, and disassembly on `riscv64`.
Risks/study notes: This file is broad within one mnemonic family; compare opcode byte changes to understand signedness encoding. Masked/unmasked pairs provide clean vm-bit examples.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvfbfmin.s`
Purpose: Positive tests for vector BF16 conversion instructions.
Important symbols/configuration: Uses `+zvfbfmin`; covers narrowing `vfncvtbf16.f.f.w` and widening `vfwcvtbf16.f.f.v`, masked and unmasked, on both XLENs.
Dependencies/integration: Diagnostic intentionally mentions either `Zvfbfmin` or `Zvfofp8min`, reflecting shared opcode space/support logic.
Risks/study notes: This is a useful clue that some BF16 convert mnemonics are accepted under more than one extension umbrella in LLVM’s predicates.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvfbfwma-invalid.s`
Purpose: Negative test ensuring `zvfbfwma` does not implicitly enable scalar half-precision conversion instructions.
Important symbols/configuration: Uses `+zvfbfwma,+d`; attempts `fcvt.*.h` forms and expects `Zfh`/`Zfhmin` requirements.
Dependencies/integration: Checks feature separation between vector BF16 widening MAC support and scalar half-float ISA support.
Risks/study notes: Important semantic boundary: extension implication should not leak unrelated scalar instructions.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvfbfwma.s`
Purpose: Positive coverage for vector BF16 widening multiply-add.
Important symbols/configuration: Requires `+zvfbfwma`; tests `vfwmaccbf16.vv` and `.vf`, masked and unmasked, on both 32/64-bit targets.
Dependencies/integration: Covers encoding, disassembly, and missing-extension diagnostics for `Zvfbfwma`.
Risks/study notes: The `.vf` form demonstrates scalar FPR integration into vector BF16 instructions.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvfofp8min.s`
Purpose: Positive coverage for OFP8 conversion instructions.
Important symbols/configuration: Uses `+experimental-zvfofp8min`; tests `vfncvtbf16.sat.f.f.w`, `vfncvt.f.f.q`, and `vfncvt.sat.f.f.q`, masked.
Dependencies/integration: Verifies `Zvfofp8min` gating on both XLENs with objdump round-trip.
Risks/study notes: The presence of a `bf16`-named saturating convert under OFP8 support is notable; likely shared conversion opcode territory worth tracing in TableGen/decoder definitions.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvkb.s`
Purpose: Positive coverage for vector crypto-oriented bit-manipulation instructions.
Important symbols/configuration: Requires `+zve32x,+zvkb`; covers `vandn`, `vbrev8.v`, `vrev8.v`, `vrol`, `vror`, and `vror.vi`, all masked.
Dependencies/integration: Tests gating to `Zvkb`, encoding, and canonical disassembly.
Risks/study notes: `vror.vi` immediate `33` is useful for studying how element-width-relative shift immediates are represented textually vs encoded.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvkg.s`
Purpose: Positive coverage for vector GCM instructions.
Important symbols/configuration: Uses `+zve32x,+zvkg`; tests `vghsh.vv` and `vgmul.vv`.
Dependencies/integration: Minimal feature-gate/encoding/objdump coverage for the `Zvkg` extension.
Risks/study notes: Small file; it mainly documents opcode existence and exact gating message.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvkgs.s`
Purpose: Positive coverage for vector-scalar GCM instructions.
Important symbols/configuration: Requires `+zve32x,+experimental-zvkgs`; tests `vghsh.vs` and `vgmul.vs`.
Dependencies/integration: Mirrors `zvkg.s` but for scalar-fed variants and the `Zvkgs` feature bit.
Risks/study notes: Compare with `zvkg.s` to see the `.vv` vs `.vs` opcode split under separate extensions.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvkned-invalid.s`
Purpose: Negative overlap tests for vector AES single-round instructions.
Important symbols/configuration: Uses `+zve64x,+zvkned`; checks `vaesdf/ef/dm/em/esz.vs` with destination overlapping source.
Dependencies/integration: Assembler operand validation for crypto vector-scalar AES forms.
Risks/study notes: `.vs` crypto operations have stricter overlap rules than plain scalar ops; this file documents those hazards.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvkned.s`
Purpose: Positive coverage for vector AES encryption/decryption and key schedule instructions.
Important symbols/configuration: Requires `+zve32x,+zvkned`; covers `vaesdf/ef/dm/em` in `.vv` and `.vs`, `vaeskf1.vi`, `vaeskf2.vi`, and `vaesz.vs`, with edge immediates and `v0` destination samples.
Dependencies/integration: Tests encoding and gating for both round ops and key-schedule ops within `Zvkned`.
Risks/study notes: Immediate ranges for `vaeskf*` are sampled at low and high values. This file is a good map of the extension’s subfamilies.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvknh-invalid.s`
Purpose: Negative overlap tests for SHA-2 vector instructions.
Important symbols/configuration: Uses `+zve64x,+zvknha`; checks both `vsha2ms` and compression ops `vsha2ch/vsha2cl` for destination overlap with either source.
Dependencies/integration: Confirms register-group conflict checking for hash-specific vector ops.
Risks/study notes: The paired cases show both source operands are protected against overlap here.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvknh.s`
Purpose: Positive coverage for SHA-2 vector instructions across two subextensions.
Important symbols/configuration: Uses `+zve32x,+zvknha` on `riscv32` and `+zve64x,+zvknhb` on `riscv64`; tests `vsha2ms.vv`, `vsha2ch.vv`, `vsha2cl.vv`.
Dependencies/integration: Interesting split: positive assembly is accepted under both `zvknha` and `zvknhb`, but negative diagnostics reference `Zvknha`.
Risks/study notes: Good place to inspect how LLVM models extension implication/aliasing between SHA-256-only and SHA-512-capable subsets.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvksed-invalid.s`
Purpose: Negative overlap test for SM4 round vector-scalar form.
Important symbols/configuration: Uses `+zve64x,+zvksed`; checks `vsm4r.vs v10, v10`.
Dependencies/integration: Asserts vector register-group overlap rejection.
Risks/study notes: Very targeted; complements the broader positive file.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvksed.s`
Purpose: Positive coverage for SM4 block cipher instructions.
Important symbols/configuration: Requires `+zve32x,+zvksed`; covers `vsm4k.vi` with two immediates and `vsm4r.vv/.vs`.
Dependencies/integration: Tests encoding and gating for both key schedule and round-transform subfamilies.
Risks/study notes: The sampled immediates show upper-end encoding behavior for `vsm4k.vi`.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvksh-invalid.s`
Purpose: Negative overlap tests for SM3 hash instructions.
Important symbols/configuration: Uses `+zve64x,+zvksh`; checks `vsm3me.vv` and `vsm3c.vi` with `vd` overlapping forbidden source groups.
Dependencies/integration: Validates operand hazard logic for hash instructions.
Risks/study notes: The invalid `vsm3c.vi` case implies the immediate form still has vector group overlap constraints via its source operand.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvksh.s`
Purpose: Positive coverage for SM3 hash instructions.
Important symbols/configuration: Requires `+zve32x,+zvksh`; tests `vsm3c.vi` and `vsm3me.vv`, including one case where `vs1` may overlap `vd`.
Dependencies/integration: Encodes a subtle operand rule: `vs1` overlap is allowed for `vsm3me.vv`, but `vs2` overlap is not.
Risks/study notes: The comment documenting allowed `vs1` overlap is the key semantic detail here.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvlsseg-invalid.s`
Purpose: Negative overlap tests for indexed segment vector loads.
Important symbols/configuration: Uses only `+v`; covers `vluxseg*ei*` and `vloxseg*ei*` across NF=2..8 and various index widths, with index vector groups overlapping destination groups.
Dependencies/integration: Stress-tests assembler overlap logic for segment load destination register groups versus index source groups.
Risks/study notes: This is a dense edge-case file. It shows overlap legality depends on both segment count and index vector starting register.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvlsseg.s`
Purpose: Large positive coverage matrix for RVV segment load/store instructions, including unit-stride, fault-only-first, strided, unordered indexed, ordered indexed, and store counterparts.
Important symbols/configuration: Uses `+v` with `-M no-aliases`; enumerates NF=2..8, EEW 8/16/32/64, masked/unmasked forms, and both register and `0(base)` syntax normalization. Gating messages distinguish `V`/`Zve32x` from `V`/`Zve64x` for 64-bit EEW cases.
Dependencies/integration: Core MC/disassembler regression suite for a large opcode surface. Also checks syntax canonicalization by disassembling `0(a0)` back to `(a0)`.
Risks/study notes: This is primarily a coverage table, so maintenance risk is high when mnemonic formatting or alias policy changes. Study one NF block and one store/load subtype first, then generalize the encoding pattern.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvvfmm-invalid-encoding.s`
Purpose: Decoder negative test for reserved masked encoding in `Zvvfmm`.
Important symbols/configuration: Under `+experimental-zvvfmm`, raw `.insn 0x4, 0x51421457` must disassemble as `<unknown>`, not `vfmmacc.vv`.
Dependencies/integration: Exercises disassembler decode tables directly, bypassing assembler parsing.
Risks/study notes: This guards a reserved `vm=0` encoding hole for non-widening `vfmmacc.vv`; essential for decoder correctness, not just assembler validation.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvvfmm-invalid.s`
Purpose: Negative operand validation for floating-point matrix multiply-accumulate instructions.
Important symbols/configuration: Uses `+experimental-zvvfmm`; checks that `vfmmacc.vv` rejects masks, widening/scaled forms require `v0.scale`, only `v0.scale` is accepted, and `vd/vs1/vs2` cannot overlap `v0.scale`. Also checks too-few-operands for implicit-scale forms `vfwimmacc/vfqimmacc/vf8wimmacc`.
Dependencies/integration: Validates custom operand kinds and reserved mask semantics in the assembler.
Risks/study notes: The `.scale` operand is the central concept. This file is the best reference for how LLVM models scale-controlled matrix ops as distinct from ordinary masked vector instructions.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvvfmm.s`
Purpose: Positive coverage for floating-point matrix multiply-accumulate instructions.
Important symbols/configuration: Requires `+experimental-zvvfmm`; covers `vfmmacc`, widening/scaled `vfwmmacc/vfqmmacc/vf8wmmacc` with and without `v0.scale`, plus implicit-scale forms `vfwimmacc/vfqimmacc/vf8wimmacc`.
Dependencies/integration: Tests encoding and feature gating for both plain and scale-controlled matrix FP ops.
Risks/study notes: Compare with invalid tests to separate legal unmasked base forms from legal `.scale` forms. The opcode family is compactly represented by changes in the top encoding byte.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvvmm-invalid.s`
Purpose: Negative tests for integer matrix MAC instructions rejecting mask operands.
Important symbols/configuration: Uses `+experimental-zvvmm`; verifies `vmmacc`, `vwmmacc`, `vqmmacc`, `v8wmmacc` all reject `v0.t`.
Dependencies/integration: Confirms these instructions are unmasked-only in assembler syntax.
Risks/study notes: Small but important ISA semantic guardrail; easy to regress if generic vector mask parsing leaks in.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvvmm.s`
Purpose: Positive coverage for integer matrix multiply-accumulate instructions.
Important symbols/configuration: Requires `+experimental-zvvmm`; covers `vmmacc.vv`, `vwmmacc.vv`, `vqmmacc.vv`, `v8wmmacc.vv`.
Dependencies/integration: Straightforward encoding/disassembly/gating checks for `Zvvmm`.
Risks/study notes: Best read alongside `zvvfmm.s` to compare the integer and FP matrix opcode families.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvzip-invalid.s`
Purpose: Negative overlap and mask-alias tests for experimental zip/unzip vector instructions.
Important symbols/configuration: Uses `+experimental-zvzip`; checks `vzip.vv`, `vpaire.vv`, `vpairo.vv`, `vunzipe.v`, `vunzipo.v` for `vd`/source overlap and `vd=v0` with `v0.t`.
Dependencies/integration: Covers both ordinary source-group conflict and mask-register conflict for these permutation ops.
Risks/study notes: Distinguishes binary zip/pair ops from unary unzip ops, both subject to overlap rules.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvzip.s`
Purpose: Positive assembly/objdump coverage for experimental zip/pair/unzip operations.
Important symbols/configuration: Uses `+experimental-zvzip` and `-riscv-no-aliases`; tests masked/unmasked `vzip.vv`, `vpaire.vv`, `vpairo.vv`, `vunzipe.v`, `vunzipo.v` on both XLENs.
Dependencies/integration: Focused on exact mnemonic/encoding rendering rather than feature-gate negatives.
Risks/study notes: There appears to be a duplicated `vunzipe.v` check where `vunzipo.v` masked might have been expected; worth flagging as a possible copy/paste oddity in test intent.

## `sources/llvm-project/llvm/test/MC/RISCV/rvxtheadbs-valid.s`
Purpose: Positive coverage for T-Head bit-test instruction `th.tst`.
Important symbols/configuration: Requires `+xtheadbs`; tests immediates `1` and `31` on both `riscv32` and `riscv64`.
Dependencies/integration: Validates vendor extension feature gating, encoding, and objdump rendering.
Risks/study notes: Simple vendor-extension smoke test; immediate range edges are partially sampled.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzaamo-valid.s`
Purpose: Positive coverage for AMO word instructions under either base `A` or standalone `Zaamo`.
Important symbols/configuration: Runs each test under `+a` and `+zaamo`, with `-M no-aliases`; covers all standard `.w` AMOs and all ordering suffixes `.aq`, `.rl`, `.aqrl`.
Dependencies/integration: Verifies feature factoring in LLVM: AMO arithmetic ops can be enabled by full atomic extension or the AMO subset extension.
Risks/study notes: Useful matrix for AQ/RL bit placement. Because the same instruction set is tested twice under different features, this file documents extension decomposition behavior.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzabha-invalid.s`
Purpose: Negative syntax/feature-rule tests for byte/halfword AMOs.
Important symbols/configuration: Uses `+a,+zabha`; checks mandatory parenthesized memory operand, zero-only offset restriction, invalid suffix spellings, and non-zero offsets on `amocas.b/h`.
Dependencies/integration: Assembler syntax validation for narrowed AMO memory operands and suffix parsing.
Risks/study notes: The zero-offset rule is explicit and important: syntax accepts optional offsets only when they are `0`.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzabha-valid.s`
Purpose: Positive coverage for byte and halfword AMOs introduced by `Zabha`.
Important symbols/configuration: Requires `+a,+zabha`; covers `.b` and `.h` AMO families across all operations and AQ/RL suffix combinations.
Dependencies/integration: Extends the standard AMO opcode matrix to subword widths and verifies disassembly on both XLENs.
Risks/study notes: Structurally mirrors `rvzaamo-valid.s`; good for comparing width encoding changes.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzabha-zacas-valid.s`
Purpose: Positive coverage for byte/halfword compare-and-swap when `Zabha` is combined with `Zacas`, plus negative gating when `Zacas` is absent.
Important symbols/configuration: Requires `+a,+zabha,+zacas` for success; tests `amocas.b/h` with and without explicit `0(offset)`, zero-register cases, and AQ/RL suffixes.
Dependencies/integration: Documents that `Zabha` supplies widths while `Zacas` supplies CAS semantics; both are required.
Risks/study notes: Good example of cross-extension composition. Missing-`Zacas` diagnostics are part of the contract.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzacas-valid.s`
Purpose: Positive coverage for word/doubleword compare-and-swap under `Zacas`.
Important symbols/configuration: Uses `+a,+zacas`; tests `amocas.w` and `amocas.d`, optional explicit zero offset, zero-register cases, and AQ/RL suffixes.
Dependencies/integration: Similar structure to `rvzabha-zacas-valid.s` but for base widths.
Risks/study notes: Confirms `Zacas` stands alone for W/D forms, while B/H forms need `Zabha` in addition.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzalasr-valid.s`
Purpose: Positive coverage for load-acquire/store-release instructions.
Important symbols/configuration: Requires `+zalasr`; covers `lb/lh/lw.aq`, `.aqrl`, and `sb/sh/sw.rl`, `.aqrl`, with missing-extension diagnostics when run bare.
Dependencies/integration: Tests custom AQ/RL-qualified load/store mnemonics outside the AMO/LRSC space.
Risks/study notes: The file shows LLVM canonicalizes `0(a0)` to `(a0)` in disassembly. It also encodes the semantic split: loads use acquire variants, stores use release variants.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzalrsc-valid.s`
Purpose: Positive coverage for LR/SC instructions under either `A` or `Zalrsc`.
Important symbols/configuration: Runs under `+a` and `+zalrsc`; covers `lr.w` and `sc.w` with all AQ/RL suffixes and `-M no-aliases`.
Dependencies/integration: Confirms LLVM models LR/SC as available from full atomic extension or the dedicated LR/SC subset.
Risks/study notes: Another extension-decomposition test. Byte patterns are useful for locating AQ/RL bits in LR/SC encodings.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzba-valid.s`
Purpose: Positive coverage for basic address-generation instructions in `Zba`.
Important symbols/configuration: Requires `+zba`; tests `sh1add`, `sh2add`, `sh3add`.
Dependencies/integration: Minimal assembler/disassembler smoke test for a small scalar extension.
Risks/study notes: Only register-register forms are covered here.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzbb-valid.s`
Purpose: Positive coverage for scalar `Zbb` bit-manipulation instructions.
Important symbols/configuration: Requires `+zbb`; covers count operations, sign-extend ops, min/max families, logical negate variants, rotates, rotate-immediate, and `orc.b`.
Dependencies/integration: Broad scalar MC regression for a core bitmanip subset.
Risks/study notes: Includes `rori` boundary examples `31` and `0`, helpful for immediate encoding study.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzbc-valid.s`
Purpose: Positive coverage for scalar carryless multiply instructions.
Important symbols/configuration: Requires `+zbc`; tests `clmul`, `clmulr`, `clmulh`.
Dependencies/integration: Straightforward feature-gate/encoding coverage.
Risks/study notes: Small file, mainly a scalar analog to vector carryless multiply tests.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzbkb-valid.s`
Purpose: Positive coverage for crypto-focused bitmanip subset `Zbkb`.
Important symbols/configuration: Requires `+zbkb`; covers rotates, `andn/orn/xnor`, `pack`, `packh`, and `brev8`.
Dependencies/integration: Shows overlap between `Zbkb` and instructions also present in broader `Zbb`.
Risks/study notes: Useful for studying subset relationships: not all tested mnemonics are unique to crypto, but LLVM must accept them under this narrower feature too.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzbkc-valid.s`
Purpose: Positive coverage for crypto carryless multiply subset `Zbkc`.
Important symbols/configuration: Requires `+zbkc`, and also retests under `+zbkc,+zbc`; covers `clmul` and `clmulh`.
Dependencies/integration: Verifies instructions are accepted from the subset alone or alongside the broader `Zbc`.
Risks/study notes: This is primarily a feature-predicate decomposition test rather than an opcode-surface test.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzbkx-valid.s`
Purpose: Positive coverage for crossbar permutation instructions in `Zbkx`.
Important symbols/configuration: Requires `+zbkx`; tests `xperm8` and `xperm4`.
Dependencies/integration: Minimal scalar encoding/disassembly coverage.
Risks/study notes: The objdump invocations use `--mattr=+zbkx` even though one `llvm-mc` line omits `+`; that asymmetry is worth noting if reproducing commands manually.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzbs-valid.s`
Purpose: Positive coverage for single-bit instructions in `Zbs`.
Important symbols/configuration: Requires `+zbs`; covers register and immediate forms of `bclr`, `bset`, `binv`, `bext`.
Dependencies/integration: Standard MC regression for scalar single-bit manipulations.
Risks/study notes: Immediate examples are minimal (`1` only), so this is feature/encoding coverage more than range coverage.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzcb-invalid.s`
Purpose: Negative immediate-range tests for compressed basic bit-manipulation loads/stores.
Important symbols/configuration: Uses `+zcb`; checks `c.lbu`, `c.lhu`, `c.lh`, `c.sb`, `c.sh` reject out-of-range immediates.
Dependencies/integration: Assembler immediate constraint validation for compressed formats.
Risks/study notes: Error messages distinguish full ranges from discrete allowed sets, which reflects exact compressed encoding structure.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzcb-valid.s`
Purpose: Positive coverage for `Zcb` compressed bit-manipulation and memory instructions, including alias compression.
Important symbols/configuration: Requires `+m,+zbb,+zba,+zcb`; covers `c.zext/sext`, `c.not`, `c.mul`, compressed byte/halfword loads/stores, and aliasing from base mnemonics like `mul`, `sext.*`, `andi`, `xori`, `lh/lbu/lhu/sb/sh`.
Dependencies/integration: Tests both native compressed mnemonics and automatic compression of canonical scalar instructions by the assembler/disassembler pipeline.
Risks/study notes: This file is valuable for alias/compression study. Feature diagnostics also show combined requirements, e.g. `c.sext.b` needs both `Zbb` and `Zcb`.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzcmop-valid.s`
Purpose: Positive coverage for compressed may-be-operations (`Zcmop`) and their aliases.
Important symbols/configuration: Requires `+zcmop`; tests raw `c.mop.N` encodings and alias mappings `c.mop.1 -> c.sspush ra`, `c.mop.5 -> c.sspopchk t0`.
Dependencies/integration: Ensures assembler accepts both generic MOP names and selected architectural aliases, and objdump prints aliases where defined.
Risks/study notes: Alias policy matters here: some encodings stay as `c.mop.N`, others pretty-print to semantic names.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzcmt-invalid.s`
Purpose: Negative immediate-range tests for compressed table-jump instructions.
Important symbols/configuration: Uses `+zcmt`; checks `cm.jt` range `[0,31]` and `cm.jalt` range `[32,255]`.
Dependencies/integration: Immediate constraint validation for code-size-reduction jump-table opcodes.
Risks/study notes: The split ranges imply disjoint opcode spaces for non-linking vs linking table jumps.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzcmt-user-csr-name.s`
Purpose: Tests user-facing CSR naming for the `jvt` CSR used with `Zcmt`.
Important symbols/configuration: Uses `+zcmt`; verifies `csrrs` can reference CSR `jvt` by symbolic name or by numeric `0x017`, and objdump aliases `csrrs rd, csr, zero` to `csrr rd, jvt`.
Dependencies/integration: Connects CSR name tables, assembler parsing, and alias disassembly.
Risks/study notes: This is about CSR metadata, not table-jump opcodes directly. Good reference for how LLVM exposes extension-specific CSR names.

## `sources/llvm-project/llvm/test/MC/RISCV/rvzcmt-valid.s`
Purpose: Positive coverage for compressed table-jump instructions.
Important symbols/configuration: Requires `+zcmt`; tests `cm.jt 1` and `cm.jalt 32`, with missing-extension diagnostics on bare targets.
Dependencies/integration: Minimal opcode smoke test for `Zcmt`.
Risks/study notes: The chosen immediates hit the low end of each valid range and pair naturally with the invalid file.


