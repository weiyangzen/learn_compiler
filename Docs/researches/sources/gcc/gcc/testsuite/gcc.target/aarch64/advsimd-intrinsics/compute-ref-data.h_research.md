# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/compute-ref-data.h

## Purpose
Defines the shared input buffers and reference data consumed by AdvSIMD runtime tests when loading vectors and checking expected results.

## Important APIs/Data Structures
Important macro APIs: `MY_INIT_TABLE`, `MY_INIT_TABLE2`, `MY_INIT_TABLE3`, `MY_INIT_TABLE4`, `VECT_VAR_DECL_INIT`, `VECT_VAR_DECL_INIT4`, `VECT_ARRAY_INIT2`, `VECT_ARRAY_INIT3`, `VECT_ARRAY_INIT4`, `INIT_TABLE_1`, `INIT_TABLE2_1`, `INIT_TABLE3_1`, .... Shared file-scope data/buffers include `  VECT_VAR_DECL(V,T,W,N) [] = {`.

## Control Flow
This file does not execute standalone logic; consumers include it to obtain macros, data definitions, and helper routines that shape their own runtime or compile-only flow.

## Dependencies
Direct headers: `arm_neon.h`, `arm-neon-ref.h`. These tests also depend on the local AdvSIMD support headers and on the presence of the relevant AArch64/ARM feature macros exposed by `arm_neon.h`.

## Integration Points
Integration is include-driven: many neighboring test files consume this file, so its naming conventions and helper semantics become part of the local harness contract. Macro naming and expansion rules are part of the integration surface wherever concrete function or vector-type families are synthesized from preprocessor parameters.

## Risks
Lane-oriented cases are susceptible to off-by-one errors and architecture-specific constraints on which lane indices are legal. Shared harness files concentrate maintenance risk because a small macro or reference-buffer change can affect many concrete tests simultaneously.

## Test/Build Signals
No explicit DejaGnu directives appear in the file body; behavior is inherited from the including or consuming test context. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text.
