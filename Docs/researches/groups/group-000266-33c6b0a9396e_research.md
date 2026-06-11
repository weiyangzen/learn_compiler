## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh3-nommu.s`
- Purpose: generated GAS positive test for the `sh3-nommu` ISA subset; it is meant to enumerate every accepted instruction and nothing outside that architecture.
- Important symbols/configuration: `.section .text`, entry label `sh3_nommu:`, and generator comments that encode operand classes, bit patterns, and arch guards such as `arch_sh3_nommu_up`. The file separates `Instructions introduced into sh3-nommu` from inherited sets.
- Dependencies: regenerated from `opcodes/sh-opc.h` via `gas/testsuite/gas/sh/arch/sh-opc-gen-as.pl`; consumed by SH GAS tests that assemble this file under the matching architecture option.
- Integration role: acts as an exhaustive acceptance oracle for SH3-without-MMU control-state instructions like `ldc/stc` of `SSR`, `SPC`, and `Rn_BANK`, plus status ops `clrs` and `sets`.
- Risks and study notes: `.align 2` before PC-relative `mov.l`/`mova` is test-significant; comments expose opcode aliases (`bt.s`/`bt/s`, `bf.s`/`bf/s`, `muls.w`/`muls`) that can affect expected output churn. This file’s main architectural delta is privileged/system-register coverage, not new ALU behavior.

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh3.s`
- Purpose: generated positive test for the full `sh3` architecture, layering SH3 MMU-capable instructions on top of `sh3-nommu`.
- Important symbols/configuration: `.section .text`, label `sh3:`, one architecture-native addition `ldtlb`, then a long inherited list including the `sh3-nommu` system-register instructions.
- Dependencies: same generator pipeline from `sh-opc-gen-as.pl` and `opcodes/sh-opc.h`; the architecture ancestry recorded in comments is part of the visible specification.
- Integration role: validates that GAS enables the TLB-management instruction for `sh3` while preserving the broader inherited instruction set.
- Risks and study notes: this file is almost entirely inheritance, so regressions often come from architecture classification in opcode tables rather than assembly syntax here. The key distinction from `sh3-nommu.s` is MMU/TLB presence, represented only by `ldtlb`.

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh3e.s`
- Purpose: generated acceptance test for `sh3e`, combining SH3 core/system instructions with the SH floating-point subset inherited from `sh2e` and `sh2a-or-sh3e`.
- Important symbols/configuration: `.section .text`, label `sh3e:`, no new instructions introduced locally, but many inherited FP ops appear: `fadd`, `fdiv`, `fmov`, `fabs`, `fsqrt`, `fmac`, `ftrc`, plus `FPUL`/`FPSCR` register transfers.
- Dependencies: generated from opcode metadata; depends on assembler support for mixed integer/system and FP operand classes reflected in comment metadata like `F_REG_N`, `FPUL_M`, and `FPSCR_N`.
- Integration role: proves that `sh3e` accepts SH3 control-register instructions together with the scalar FP instruction family, including load/store and conversion paths.
- Risks and study notes: because the file has no “introduced into sh3e” body, the interesting part is the inherited architecture lattice. Pay attention to which FP ops come from `arch_sh2e_up` versus `arch_sh2a_or_sh3e_up`; that split is the visible explanation for why `fsqrt` is present alongside older SH2E FP instructions.

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh4-nofpu.s`
- Purpose: generated positive test for `sh4-nofpu`, covering SH4 non-FPU system/cache instructions while excluding floating-point extensions.
- Important symbols/configuration: `.section .text`, label `sh4_nofpu:`, no local additions section content, but inherited instructions include SH4 no-FPU deltas such as `SGR`/`DBR` moves, `movca.l`, and cache ops `ocbi`, `ocbp`, `ocbwb`.
- Dependencies: generated from `sh-opc.h` architecture tags including `arch_sh4_nommu_nofpu_up`; assembled by GAS tests under SH4 no-FPU mode.
- Integration role: checks that SH4 privileged/cache-management instructions are enabled even when FPU support is absent, while still inheriting SH3-era control-register and TLB instructions.
- Risks and study notes: this file’s “introduced” section is empty because the actual deltas come from ancestor `sh4-nommu-nofpu`; understanding failures requires tracing the ancestry comments. `movca.l` and cache ops are ABI/tooling-relevant because they affect memory-system semantics despite being just syntax tests here.

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh4-nommu-nofpu.s`
- Purpose: generated acceptance test for the SH4 no-MMU, no-FPU baseline that introduces SH4-specific cache and debug/system-register instructions.
- Important symbols/configuration: `.section .text`, label `sh4_nommu_nofpu:`, explicit new instructions include `ldc/stc` and `ldc.l/stc.l` for `SGR` and `DBR`, `movca.l`, and cache block operations `ocbi`, `ocbp`, `ocbwb`.
- Dependencies: generated from the opcode table; depends on architecture guard `arch_sh4_nommu_nofpu_up` embedded in comments.
- Integration role: this is the concrete source of many SH4 non-FPU instructions later inherited by `sh4-nofpu`, `sh4`, `sh4a-nofpu`, and `sh4a`.
- Risks and study notes: the visible architectural jump is mostly system/cache state, not core arithmetic. Because later files inherit this list wholesale, a bad opcode classification here propagates broadly across SH4-family tests.

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh4.s`
- Purpose: generated positive test for full `sh4`, combining SH4 integer/system/cache features with advanced floating-point, vector, and matrix instructions.
- Important symbols/configuration: `.section .text`, label `sh4:`, explicit SH4 additions are `fipr`, `frchg`, `fsca`, `fsrra`, and `ftrv`. Inherited FP coverage also includes double-precision and register-bank-sensitive forms such as `dr`, `xd`, `fv`, and `xmtrx`.
- Dependencies: generated from opcode metadata across many ancestor architectures; relies on GAS understanding both integer and rich FP operand classes.
- Integration role: acts as the broadest visible SH4 feature acceptance test, validating vector/matrix FP instructions on top of SH4 no-FPU system instructions and earlier SH2E/SH3E FP subsets.
- Risks and study notes: this file mixes many alias-like or encoding-overloaded FP forms, so architecture gating bugs are more likely than syntax bugs. `frchg`/`fschg` and `dr`/`xd` forms are especially worth studying because they reflect register-bank/view changes rather than simple new mnemonics.

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh4a-nofpu.s`
- Purpose: generated acceptance test for `sh4a-nofpu`, adding SH4A memory-ordering, cache, and atomic-support instructions without FPU features.
- Important symbols/configuration: `.section .text`, label `sh4a_nofpu:`, SH4A-native instructions are `icbi`, `movco.l`, `movli.l`, `movua.l` (plain and post-increment), `prefi`, and `synco`.
- Dependencies: generated from `sh-opc.h` using `arch_sh4a_nofpu_up`; depends on inherited SH4 no-FPU system/cache instructions from earlier files.
- Integration role: validates assembler enablement for SH4A synchronization and cache-control instructions layered over the SH4 integer/system baseline.
- Risks and study notes: this file is important for toolchain correctness around concurrency-adjacent instructions, but it still only checks accept/reject behavior, not semantics. `movua.l` and the `movli.l`/`movco.l` pair are the clearest SH4A deltas to track.

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh4a.s`
- Purpose: generated positive test for full `sh4a`, adding the final FP architecture toggle `fpchg` on top of `sh4a-nofpu` and full SH4 floating-point support.
- Important symbols/configuration: `.section .text`, label `sh4a:`, only locally introduced instruction is `fpchg`; everything else is inherited, including SH4 vector/matrix FP ops and SH4A no-FPU sync/cache ops.
- Dependencies: generator-driven from the opcode table; depends on the full architecture ancestry captured in comments, especially `sh4`, `sh4a-nofpu`, and FP-capable ancestors.
- Integration role: serves as the maximal visible SH-family acceptance matrix in this subset, combining integer, privileged, cache, synchronization, scalar FP, double FP, and vector/matrix FP instructions.
- Risks and study notes: because `fpchg` is the only explicit delta, many failures will actually originate in inherited architecture tagging. Study `fpchg` together with `frchg` and `fschg`: the three together mark SH4/SH4A FP mode and register-view transitions more than new arithmetic capability.
