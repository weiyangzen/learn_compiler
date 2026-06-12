# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/arm-neon-ref.h

## Purpose
Provides the shared reference harness for AdvSIMD intrinsic tests, including vector naming macros, result buffers, cleanup helpers, and lane-by-lane comparison routines used by many runtime tests.

## Important APIs/Data Structures
Key helper types: `hmfloat8_t`, `hfloat16_t`, `hfloat32_t`, `hfloat64_t`, `hbfloat16_t`. Important macro APIs: `_ARM_NEON_REF_H_`, `FP16_SUPPORTED`, `AARCH64_ONLY`, `MFLOAT8_SUPPORTED`, `MFLOAT8_ONLY`, `MFLOAT8`, `CONVERT`, `BITEQUAL`, `xSTR`, `STR`, `xNAME1`, `xNAME`, .... Helper routines defined directly here include `__read_neon_cumulative_sat(void)`, `clean_results(void)`.

## Control Flow
This file does not execute standalone logic; consumers include it to obtain macros, data definitions, and helper routines that shape their own runtime or compile-only flow. Explicit loops appear in validation helpers to iterate across vector lanes or buffer elements during reference checking.

## Dependencies
Direct headers: `stdio.h`, `inttypes.h`. These tests also depend on the local AdvSIMD support headers and on the presence of the relevant AArch64/ARM feature macros exposed by `arm_neon.h`.

## Integration Points
Integration is include-driven: many neighboring test files consume this file, so its naming conventions and helper semantics become part of the local harness contract. Macro naming and expansion rules are part of the integration surface wherever concrete function or vector-type families are synthesized from preprocessor parameters.

## Risks
Lane-oriented cases are susceptible to off-by-one errors and architecture-specific constraints on which lane indices are legal. Shared harness files concentrate maintenance risk because a small macro or reference-buffer change can affect many concrete tests simultaneously.

## Test/Build Signals
No explicit DejaGnu directives appear in the file body; behavior is inherited from the including or consuming test context. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text.
