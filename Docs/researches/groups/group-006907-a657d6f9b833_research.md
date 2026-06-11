## `sources/llvm-project/llvm/test/MC/ARM/mve-load-store.s`
Purpose: exhaustive MC regression for ARM MVE load/store parsing and encoding, covering `vldrb/vstrb`, `vldrh/vstrh`, `vldrw/vstrw`, `vldrd/vstrd`, scalar base+imm, writeback, post-index, SP forms, vector-offset forms (`[rN, qM]`, `uxtw` scales), vector-pointer forms (`[qN]`), predicated aliases after `vpste`, and accepted mnemonic aliases like `.8/.16/.32`, `.s/.u/.f`. Dependencies/integration: drives `llvm-mc` with and without `+mve` and locks both encodings and diagnostics; main risks are tight operand rules (immediate ranges/scales, base register class, Q register range for pointer forms, dest/offset or dest/pointer anti-aliasing) and duplicated/ordering-sensitive checks that are useful when studying ARM MVE addressing classes.

## `sources/llvm-project/llvm/test/MC/ARM/mve-minmax.s`
Purpose: validates MVE min/max encodings across integer `vmin/vmax` and floating `vminnm/vmaxnm`, plus VPT-suffixed aliases (`vmint`, `vmine`) inside a `vpste` block. Dependencies/integration: splits behavior between `+mve` and `+mve.fp,+fp64`, using `CHECK-NOFP-NOT` to prove FP forms are rejected without MVE FP; main study point is that integer min/max belongs to base MVE while NaN-min/max is FP-gated.

## `sources/llvm-project/llvm/test/MC/ARM/mve-misc.s`
Purpose: covers miscellaneous MVE instructions outside arithmetic families: `vpsel`, `vpnot`, loop-control setup/teardown (`wlstp`, `dlstp`, `letp`, `lctp`), and `vpselt/vpsele` aliases. Dependencies/integration: the file is mostly about assembler-side operand validation and encoding for loop-end/start immediates, LR-only forms, allowed source registers, and VPT predicate syntax; the main risks are offset multiple-of-2/range rules and the distinction between generally predicable IT instructions and MVE-only VPT constructs.

## `sources/llvm-project/llvm/test/MC/ARM/mve-qdest-qsrc.s`
Purpose: exercises MVE instructions where both primary operands are vector registers, including FP converts (`vcvt*`), saturating dual multiply-add/subtract families (`vqdml*`, `vqrdml*`), complex multiply/add (`vcmul`, `vcadd`, `vhcadd`), widening/narrowing moves (`vqmov*`, `vmovn*`), and predicated aliases at the end. Dependencies/integration: it checks both encoding and semantic register-overlap constraints (`Qd` vs `Qn`/`Qm` identical allowed or forbidden depending on opcode), with FP-only forms hidden behind `CHECK-NOFP-NOT`; study notes should track which ops are early-clobber-like and which accept overlap.

## `sources/llvm-project/llvm/test/MC/ARM/mve-qdest-rsrc.s`
Purpose: covers vector-destination/scalar-source MVE forms: arithmetic with replicated GPR input, scalar-controlled shifts, multiply-accumulate variants, scalar-to-vector duplication patterns (`viwdup/vdwdup/vidup/vddup`), `vctp.*`, and predicated aliases. Dependencies/integration: this is a parser/encoder regression for mixed vector/GPR operand classes under `+mve` vs `+mve.fp`, and the main risks are family-specific legality (for example signed-only `vqdmlah*` forms), even-register requirements, and the small allowed immediate set `{1,2,4,8}` for duplication increments.

## `sources/llvm-project/llvm/test/MC/ARM/mve-reductions-fp.s`
Purpose: validates floating-point MVE reduction instructions `vminnmv/vminnmav/vmaxnmv/vmaxnmav` and their predicated `t/e` suffixed forms in a VPT block. Dependencies/integration: all positive coverage requires `+mve.fp,+fp64`, while `CHECK-NOFP-NOT` and `ERROR-NOFP` make sure the non-FP assembler path never accepts them; the main study note is that this file is intentionally ordered so the VPT block comes last.

## `sources/llvm-project/llvm/test/MC/ARM/mve-reductions.s`
Purpose: checks non-FP MVE reductions and accumulation-style reductions such as `vabav`, `vaddv/vaddva/vaddlv`, `vminv/vmaxv` and `vmladav*`, `vrmlaldav*`, `vmlsdav*`, including long accumulators and predicated suffixes. Dependencies/integration: this is an operand-validation heavy file for scalar accumulator register pairing rules (even/odd register constraints for 64-bit results) and for excluding unsupported cross-lane/x-suffixed unsigned forms; study notes should separate plain vector reduction, accumulating reduction, and long-accumulator reduction encodings.

## `sources/llvm-project/llvm/test/MC/ARM/mve-scalar-shift.s`
Purpose: covers scalar MVE shift/saturate instructions like `asrl/lsll/lsrl`, `sqrshr*`, `sqshl*`, `uqrsh*`, `urshr*`, alongside conditional-select aliases such as `cinc/cinv/cneg/cset/csetm/csel`. Dependencies/integration: the file proves that only the MVE scalar-shift subset is feature-gated, while the conditional-select aliases remain available without MVE, and it validates odd/even register-class restrictions, shift ranges, and saturation immediates; `nopeq` is included to keep IT-state-sensitive checks stable when non-MVE parsing fails early.

## `sources/llvm-project/llvm/test/MC/ARM/mve-shifts.s`
Purpose: broad regression for vector shift, narrow, widen, insert, and carry-shift instructions: `vshlc`, `vmovl*`, `vshll*`, `vshr*`, `vrshr*`, `vqshr*`, `vqshlu*`, `vsri/vsli`, plus vector-by-vector shift families and predicated aliases. Dependencies/integration: it locks immediate ranges per lane width and many alias spellings (`b/t`, `tt/be`, predicated `t/e` suffixes), so the main risk area is off-by-one immediate validation and keeping width-specific diagnostics consistent across many related opcodes.

## `sources/llvm-project/llvm/test/MC/ARM/mve-sqrshr-uqrshl-earlyclobber.s`
Purpose: tiny negative test ensuring scalar `sqrshr` and `uqrshl` enforce the early-clobber-style rule that destination/accumulator register `Rda` cannot equal source register `Rm`. Dependencies/integration: it is purely diagnostic coverage for the ARMv8.1-M MVE assembler matcher, and its main value is preventing silent overlap acceptance regressions in a corner that is easy to miss in larger files.

## `sources/llvm-project/llvm/test/MC/ARM/mve-vcmp.s`
Purpose: validates MVE compare instruction encoding and condition-code checking across FP (`vcmp.f16/f32`), sign-independent integer (`vcmp.i*`), signed (`vcmp.s*`), unsigned (`vcmp.u*`), scalar-zero/GPR forms, VPT-suffixed compare aliases, and scalar FP `VCMP/VCMPE` disambiguation. Dependencies/integration: it uses both MVE and MVE-FP assembler modes and is especially important for semantic diagnostics, because allowed condition codes differ by operand type; the biggest risk is alias/encoding ambiguity where VPT suffixes and scalar FP legacy instructions share encodings but must remain distinct in parsing and printing.

## `sources/llvm-project/llvm/test/MC/ARM/mve-vmov-lane.s`
Purpose: documents the v8.1-M extension that allows `Q`-register lane syntax for `vmov.32` lane moves, while still accepting legacy `D` syntax for portability from v8.0-M. Dependencies/integration: it compares `thumbv8m.main` against `thumbv8.1m.main` to pin the architecture gate, so the key study note is that acceptance here is a deliberate assembler extension, not strict spec-only behavior.

## `sources/llvm-project/llvm/test/MC/ARM/mve-vmov-pair.s`
Purpose: tests pairwise `vmov` transfers between two core registers and two fixed lanes of one `Q` register, in both directions. Dependencies/integration: it mostly validates semantic matcher rules rather than feature gates, specifically “same Q register” and required lane-pair shapes `(2,0)` or `(3,1)`; this is a good file to consult when implementing compound lane-move operand checks.

## `sources/llvm-project/llvm/test/MC/ARM/mve-vpt.s`
Purpose: checks VPT block semantics: predicated instruction forms must appear inside a matching `vpt*` block, non-predicable instructions are rejected inside VPT/IT, and different VPT mask patterns (`vpteee`, `vptttt`, `vptete`) encode correctly. Dependencies/integration: it ties together generic MVE predication syntax with downstream instruction families, and the main risk is stateful parsing/order dependence, which is why FP-sensitive `NOFP-NOT` cases are isolated at the end.

## `sources/llvm-project/llvm/test/MC/ARM/negative-immediates-fail.s`
Purpose: negative tests for ARM-mode “negative immediate” canonicalization, showing cases where values like `0xFFFFFEEE` cannot be rewritten into a valid inverse/complement instruction form. Dependencies/integration: the file checks multi-note diagnostics from `llvm-mc` rather than encodings, and the main study note is that some failures expose both operand-shape issues and secondary architectural requirements like `thumb2` for `ORN`.

## `sources/llvm-project/llvm/test/MC/ARM/negative-immediates-thumb1-fail.s`
Purpose: negative Thumb1/Cortex-M0 coverage for wrapped negative immediates that exceed Thumb1 immediate forms or need Thumb2-only instructions. Dependencies/integration: it is purely diagnostic and important for ensuring the NegativeImmediates feature does not overreach on small Thumb targets; the key risk area is preserving the exact mix of “invalid operand,” “range,” and “requires thumb2” notes.

## `sources/llvm-project/llvm/test/MC/ARM/negative-immediates-thumb1.s`
Purpose: positive Thumb1 regression for the `NegativeImmediates` feature, proving that wrapped constants like `0xFFFFFFF9` are canonicalized into opposite-sign `adds/subs` encodings on Cortex-M0. Dependencies/integration: the second RUN line with `-mattr=+no-neg-immediates` verifies the transform is feature-controlled, so the main study note is that this is assembler canonicalization behavior, not a separate ISA encoding.

## `sources/llvm-project/llvm/test/MC/ARM/negative-immediates.s`
Purpose: comprehensive positive coverage for ARM and Thumb negative-immediate canonicalization across `ADC/ADD/AND/BIC/CMP/CMN/MOV/MVN/ORR/ORN/SBC/SUB`, including wide Thumb encodings and literal `#-13` syntax. Dependencies/integration: it locks the rewrite strategy to inverse or complement instructions and pairs every success with a `+no-neg-immediates` rejection path; the main risk is breadth, since many instructions share the feature but rewrite differently.

## `sources/llvm-project/llvm/test/MC/ARM/neon-abs-encoding.s`
Purpose: simple NEON encoding lock for `vabs` and `vqabs` across `d` and `q` registers, signed integer widths, and FP32. Dependencies/integration: this is pure encoding coverage for classic ARM NEON on Cortex-A8, and its study value is mostly as a baseline reference for unary NEON opcode layout.

## `sources/llvm-project/llvm/test/MC/ARM/neon-absdiff-encoding.s`
Purpose: encodes absolute-difference and accumulate variants `vabd/vabdl/vaba/vabal` for signed, unsigned, and FP32 forms over `d` and `q` operands. Dependencies/integration: it is another encoding-lock file for classic NEON, and the main study note is the systematic progression from narrow to long and from plain difference to accumulate.

## `sources/llvm-project/llvm/test/MC/ARM/neon-add-encoding.s`
Purpose: large NEON add-family regression covering `vadd`, `vaddl`, `vaddw`, `vhadd`, `vrhadd`, `vqadd`, `vaddhn`, `vraddhn`, plus many two-operand aliases. Dependencies/integration: it tests pure encoding normalization on Cortex-A8, with repeated alias cases ensuring the printer/parser canonicalize omitted destination operands correctly; the main risk is alias explosion across `d/q` forms and signed/unsigned/FP width variants.

## `sources/llvm-project/llvm/test/MC/ARM/neon-bitcount-encoding.s`
Purpose: basic encoding coverage for NEON population/count-leading-sign/zero instructions `vcnt`, `vclz`, and `vcls` over multiple element widths and `d/q` registers. Dependencies/integration: this is straightforward reference coverage for unary integer NEON ops, with low semantic risk but high value as a stable opcode map.

## `sources/llvm-project/llvm/test/MC/ARM/neon-bitwise-encoding.s`
Purpose: very broad NEON bitwise/compare alias regression covering `vand/veor/vorr/vbic/vorn/vmvn/vbsl/vbit/vbif`, immediate forms, optional type suffix normalization, two-operand aliases, and compare aliases like `vclt/vcle/vaclt/vacle`. Dependencies/integration: it is a parser-normalization heavy file, not just an encoding file, because many distinct spellings collapse to identical encodings or reverse operands under alias rules; main risks are preserving suffix-insensitive behavior and alias reversal semantics.

## `sources/llvm-project/llvm/test/MC/ARM/neon-cmp-encoding.s`
Purpose: encodes classic NEON comparisons `vceq/vcge/vcgt/vtst`, zero-compare forms, reversed aliases (`vclt`, `vcle`), and absolute compares (`vacge/vacgt`, plus `vaclt/vacle` aliases). Dependencies/integration: this file is essential for alias directionality, because several mnemonics are defined as the same compare with operands swapped or compared against zero; study notes should separate true opcodes from alias-generated spellings.

## `sources/llvm-project/llvm/test/MC/ARM/neon-complex.s`
Purpose: feature-gated regression for Armv8.3-A NEON complex arithmetic: `vcmla` and `vcadd`, both vector and indexed-lane forms, across FP16/FP32, valid/invalid rotations, and valid/invalid lane indices. Dependencies/integration: it cross-tests ARM vs Thumb, `+/-neon`, `+/-fullfp16`, and v8.2A vs v8.3A to pin diagnostic precedence; the main risk is target-feature interaction, especially where Q-register forms can also suggest MVE FP notes on older architectures.

## `sources/llvm-project/llvm/test/MC/ARM/neon-convert-encoding.s`
Purpose: covers NEON conversion instructions `vcvt` between `f32`, `s32`, and `u32`, including fixed-point immediate variants and FP16/FP32 vector conversions. Dependencies/integration: this is mainly encoding-plus-alias coverage showing that `#0` fixed-point converts print as the plain convert form, so the useful study note is the distinction between true fixed-point encodings and canonical no-immediate spellings.

## `sources/llvm-project/llvm/test/MC/ARM/neon-crypto.s`
Purpose: validates ARMv8 crypto/NEON instructions for AES, SHA1/SHA256, and polynomial multiply (`vmull.p64`). Dependencies/integration: the file checks both encodings under `armv8 +crypto` and rejection under plain `armv7`, making it a clean feature-gate regression for crypto extensions layered on NEON.

## `sources/llvm-project/llvm/test/MC/ARM/neon-dup-encoding.s`
Purpose: encodes NEON `vdup` from a core register or from a lane of a `d` register, across `d/q` destinations and 8/16/32-bit element widths. Dependencies/integration: this is a compact reference file for scalar/broadcast operand forms, with low semantic complexity and good study value for lane-source encoding patterns.
