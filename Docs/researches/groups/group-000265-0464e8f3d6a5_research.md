## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2.s`
- Purpose: generated GAS acceptance test for the `sh2` ISA subset. It enumerates every instruction that should assemble for SH-2, split between SH-2 additions and inherited SH baseline instructions.
- Important symbols/configuration: `.section .text`, entry label `sh2:`, and inline opcode metadata comments showing operand classes like `A_REG_N`, `A_BDISP8`, encoding fragments like `HEX_*`, and architecture gates such as `arch_sh2_up` / `arch_sh_up`. `.align 2` is used before PC-relative longword forms (`mov.l @(8,PC),r4`, `mova`).
- Dependencies/integration role: generated from `gas/testsuite/gas/sh/arch/sh-opc-gen-as.pl` using opcode definitions from `opcodes/sh-opc.h`; this file is part of the SH assembler testsuite and serves as a profile whitelist for accepted mnemonics/operand forms.
- Risks/study notes: comments show alias pairs like `bt.s` and `bt/s`, `bf.s` and `bf/s`, so the test also locks in accepted spelling variants. Because this is positive-only coverage, profile leakage is caught by “too many instructions” changes only if regenerated/compared correctly.

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a-nofpu-or-sh3-nommu.s`
- Purpose: acceptance matrix for the union profile `sh2a-nofpu-or-sh3-nommu`, proving the assembler accepts instructions shared by those architectures.
- Important symbols/configuration: label `sh2a_nofpu_or_sh3_nommu:`; only three newly introduced instructions appear here: `pref`, `shad`, and `shld`. Everything else is inherited from `sh` and `sh2`, and the comments preserve the originating architecture tags.
- Dependencies/integration role: same generator pipeline as the other files; this one is especially about architecture-combination logic in opcode tables, not just a single CPU generation.
- Risks/study notes: union-profile files are easy places for accidental over-acceptance. If opcode gating changes in `sh-opc.h`, this file will reflect subtle regressions around cache-control (`pref`) and variable-shift semantics (`shad`/`shld`).

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a-nofpu-or-sh4-nommu-nofpu.s`
- Purpose: generated whitelist for the `sh2a-nofpu-or-sh4-nommu-nofpu` combined profile.
- Important symbols/configuration: label `sh2a_nofpu_or_sh4_nommu_nofpu:`; there are no “introduced into” instructions in this file, so its meaning is entirely inherited-set composition from `sh`, `sh2`, and `sh2a-nofpu-or-sh3-nommu`.
- Dependencies/integration role: tests the architecture lattice in GAS, ensuring that a higher-level union profile resolves to the exact inherited instruction surface without adding extra opcodes.
- Risks/study notes: empty “introduced” section is meaningful and fragile; a future opcode-tag change could silently add or remove instructions here. This file is a good study point for understanding how SH architecture aliases are assembled from ancestor profiles.

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a-nofpu.s`
- Purpose: acceptance test for SH-2A without FPU support, covering its larger integer/control-flow extension set and 32-bit encodings.
- Important symbols/configuration: label `sh2a_nofpu:`; notable additions include `ldc/stc` with `TBR`, delayed-control variants (`jsr/n`, `rts/n`, `rtv/n`), banked-memory ops (`ldbank`, `stbank`, `resbank`), bit-manipulation forms (`bclr`, `bset`, `bld`, `bst`, `band*`, `bor*`, `bxor*`), saturation/clip ops, and wide-immediate or wide-displacement instructions marked with `arch_op32` such as `movi20`, `movi20s`, and 12-bit displacement loads/stores.
- Dependencies/integration role: exercises assembler support for mixed 16-bit and 32-bit SH-2A encodings; inline operand macros like `DISP1_12BY4`, `IMM0_20`, and `A_DISP2_TBR` are visible evidence that the generator is validating nontrivial encoding families.
- Risks/study notes: the duplicated source text `movml.l ...` lines annotated as `movmu.l` show that accepted syntax and opcode identity are not always one-to-one in these generated tests, so reading the comment payload matters. `arch_op32` forms are especially sensitive because mis-sizing or alignment bugs can break encoding while still looking syntactically similar.

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a-or-sh3e.s`
- Purpose: whitelist for the shared profile `sh2a-or-sh3e`, mainly combining integer SH2A/SH3 features with SH-2E single-precision FPU support.
- Important symbols/configuration: label `sh2a_or_sh3e:`; the only newly introduced instruction here is `fsqrt fr1`, while inherited content pulls in SH-2E floating-point register transfers and scalar FP arithmetic (`fadd`, `fdiv`, `fmov`, `ftrc`, `fldi0/1`, `fmac`, etc.) plus `pref`, `shad`, and `shld`.
- Dependencies/integration role: validates that architecture merging keeps the SH-2E FP surface and adds the extra `fsqrt` gate from this combined profile. The inline comments distinguish integer operand classes from FP classes (`F_REG_N`, `FPUL_M`, `FPSCR_N`).
- Risks/study notes: this file is a good reference for the boundary between SH-2E and later FP-capable profiles. Because SH floating instructions often reuse encoding patterns with different register classes, wrong architecture gating is a realistic regression vector.

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a-or-sh4.s`
- Purpose: generated test for the SH-2A-or-SH-4 profile, focused on double-precision / extended FP capabilities on top of the shared integer base.
- Important symbols/configuration: label `sh2a_or_sh4:`; newly introduced instructions are double-precision and extended-register forms like `fabs dr2`, `fadd dr4,dr2`, `fmov xd4,xd2`, `fmov.d`, `fcnvds`, `fcnvsd`, `fschg`, `fsqrt dr2`, and `ftrc dr2,FPUL`. Comments use `D_REG_*` and `DX_REG_*` to expose the widened register classes.
- Dependencies/integration role: complements `sh2a-or-sh3e.s` by testing the richer SH-4-style FP model while inheriting the same integer and SH-2E scalar FP baseline.
- Risks/study notes: this file mixes several FP register namespaces that are easy to mis-gate in opcode tables. It is also a useful study artifact for seeing where scalar `fr*` support ends and `dr*` / `xd*` encodings begin.

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a.s`
- Purpose: full SH-2A acceptance list, combining SH-2A integer/control extensions with both single- and double-precision FP features.
- Important symbols/configuration: label `sh2a:`; the only new instructions relative to ancestors are 32-bit displacement FP memory forms: `fmov.d xd4,@(2048,r4)`, `fmov.d @(2048,r5),xd2`, `fmov.s fr2,@(2048,r4)`, and `fmov.s @(2048,r5),fr1`, all flagged `arch_op32`. The inherited body then aggregates the entire SH-2A integer set plus SH-2E and SH-4-like FP sets.
- Dependencies/integration role: this is the broadest generated whitelist in the subset and effectively tests that ancestor composition reconstructs the complete SH-2A feature surface.
- Risks/study notes: because nearly everything is inherited, regressions may come from ancestor-tag edits rather than direct SH-2A entries. The FP 12-bit displacement forms are likely high-value cases for assembler sizing and operand-decoding bugs.

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2e.s`
- Purpose: acceptance file for SH-2E, the scalar floating-point extension on top of SH-2.
- Important symbols/configuration: label `sh2e:`; new instructions cover FP control register moves (`FPUL`, `FPSCR`) and scalar FP ops over `fr*`: `fabs`, `fadd`, `fcmp/*`, `fdiv`, `fldi0/1`, `flds`, `float`, `fmac`, `fmov(.s)`, `fmul`, `fneg`, `fsts`, `fsub`, `ftrc`.
- Dependencies/integration role: provides the FP-capable ancestor used later by combined SH2A/SH4 profile tests. The file still inherits all SH and SH-2 integer instructions, so it checks coexistence of FP and classic integer encodings.
- Risks/study notes: several instructions appear in both generic and suffixed forms (`fmov` and `fmov.s`) with identical encodings in comments, so mnemonic alias handling is part of what this test freezes. This is the cleanest single-file starting point for studying SH scalar FP support.

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh3-dsp.s`
- Purpose: acceptance list for the `sh3-dsp` profile, combining SH-3 MMU/control features with the DSP extension’s special registers, memory modes, and packed/parallel instructions.
- Important symbols/configuration: label `sh3_dsp:`; notable additions include system/control ops from SH-3 (`clrs`, `sets`, `ldtlb`, banked register moves, `SSR`/`SPC`) plus DSP-specific register transfers (`MOD`, `RS`, `RE`, `DSR`, `A0`, `X0/X1`, `Y0/Y1`), PC-relative DSP loads (`ldre`, `ldrs`), repeat/setrc control, and a large packed/DSP opcode family (`movs.*`, `movx.w`, `movy.w`, `pmuls`, `padd*`, `psub*`, `pand`, `pxor`, `por`, `pabs`, `pcopy`, `plds`, `psts`, `nopx`, `nopy`).
- Dependencies/integration role: this is the most encoding-dense file in the subset. Inline metadata shows nonstandard encoding helpers like `PPI`, `PPIC`, `PPI3`, `REPEAT`, DSP register classes, and addressing modes like `AS_PMOD_N`, which are critical to assembler back-end verification.
- Risks/study notes: DSP opcodes are structurally different from the rest of SH and rely heavily on special operand classes and packed encodings, so generator or opcode-table mistakes here are likely subtle. This file is the best study target for understanding how GAS models SH DSP parallel instruction formats alongside normal SH assembly.
