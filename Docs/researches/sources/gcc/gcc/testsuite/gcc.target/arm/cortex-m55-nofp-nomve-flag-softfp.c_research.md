# Research: sources/gcc/gcc/testsuite/gcc.target/arm/cortex-m55-nofp-nomve-flag-softfp.c

## Purpose
This file acts as a assembler-output capability check for Thumb code generation, softfp ABI, soft-float ABI, selected FPU feature set validated through post-build pattern matching.

## Important APIs/Data Structures
Defined functions/symbol entry points: f.

## Control Flow
The main code path is concentrated in `f`, with the test observing how GCC lowers or executes that routine under the selected Arm configuration.
Post-compilation validation is driven by dejagnu scans over assembly, function bodies, or ELF attributes rather than by verbose runtime logging.

## Dependencies
Harness directives in play: `dg-do` x1, `dg-require-effective-target` x1, `dg-additional-options` x1, `dg-final` x6.
The test is sensitive to target configuration: Thumb code generation, softfp ABI, soft-float ABI, selected FPU feature set.
Execution is gated by effective-target/skip rules, so the test only runs where the backend and multilib combination is meaningful.

## Integration Points
Integrates directly with GCC testsuite machinery: the source drives compilation and the dejagnu directives decide pass/fail from produced artifacts.

## Risks
Assembler/body regex checks are brittle: legitimate backend changes in register allocation, instruction spelling, scheduling, or canonicalization can require test updates even when behavior remains correct.

## Test/Build Signals
Primary harness action: `dg-do assemble`.
Build knobs are encoded directly in the source via: `dg-additional-options "-march=unset -mcpu=cortex-m55+nomve+nofp -mthumb -mfloat-abi=softfp -mfpu=auto --save-temps"`.
Target gating/selection: `dg-require-effective-target arm_v8_1m_mve_fp_ok`.
Pass/fail is determined through negative assembler scans, positive assembler scans.
There are 6 `dg-final` assertions in this file.
