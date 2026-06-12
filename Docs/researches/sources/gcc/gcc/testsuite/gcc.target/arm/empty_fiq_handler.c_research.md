# Research: sources/gcc/gcc/testsuite/gcc.target/arm/empty_fiq_handler.c

## Purpose
This file acts as a compile-time code-generation regression check for Thumb code generation.

## Important APIs/Data Structures
Defined functions/symbol entry points: fiq_handler.
Notable target-specific mechanisms: interrupt function attribute.

## Control Flow
The main code path is concentrated in `fiq_handler`, with the test observing how GCC lowers or executes that routine under the selected Arm configuration.

## Dependencies
Harness directives in play: `dg-do` x1, `dg-skip-if` x1, `dg-options` x1.
The test is sensitive to target configuration: Thumb code generation.
Execution is gated by effective-target/skip rules, so the test only runs where the backend and multilib combination is meaningful.

## Integration Points
Integrates directly with GCC testsuite machinery: the source drives compilation and the dejagnu directives decide pass/fail from produced artifacts.

## Risks
Heavy skip logic can mask regressions on unsupported or misconfigured multilib combinations because the test simply does not execute there.

## Test/Build Signals
Primary harness action: `dg-do compile`.
Build knobs are encoded directly in the source via: `dg-options "-mgeneral-regs-only"`.
Target gating/selection: `dg-skip-if "" { ! arm_cortex_m } { "-mthumb" }`.
