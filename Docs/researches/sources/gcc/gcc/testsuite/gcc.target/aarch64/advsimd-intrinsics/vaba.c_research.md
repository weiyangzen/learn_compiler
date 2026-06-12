# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vaba.c

## Purpose
Validates AdvSIMD intrinsic lowering and/or runtime behavior for `vaba`, typically by comparing vector results or scanning the generated assembler.

## Important APIs/Data Structures
Primary intrinsic surface: `vaba`. Top-level wrappers/helpers: `exec_vaba(void)`, `main(void)`. Important local data includes `VECT_VAR_DECL(expected,int,8,8) [] = {`, `VECT_VAR_DECL(expected,int,16,4) [] = {`, `VECT_VAR_DECL(expected,int,32,2) [] = {`, `VECT_VAR_DECL(expected,uint,8,8) [] = {`, `VECT_VAR_DECL(expected,uint,16,4) [] = {`, `VECT_VAR_DECL(expected,uint,32,2) [] = {`, `VECT_VAR_DECL(expected,int,8,16) [] = {`, `VECT_VAR_DECL(expected,int,16,8) [] = {`, .... Notable macro scaffolding: `TEST_MSG`, `TEST_VABA`, `DECL_VABA_VAR`.

## Control Flow
Execution is case-by-case through `exec_vaba`, `main`; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection. Where `main` exists, it usually just dispatches to one or more `exec_*` helpers and relies on check macros or `abort` for failure signaling.

## Dependencies
Direct headers: `arm_neon.h`, `arm-neon-ref.h`, `compute-ref-data.h`. These tests also depend on the local AdvSIMD support headers and on the presence of the relevant AArch64/ARM feature macros exposed by `arm_neon.h`.

## Integration Points
The file plugs into the shared AdvSIMD harness through common support headers, expected-result buffers, and DejaGnu directives that decide whether the case is compile-only, assemble-only, or executable. Macro naming and expansion rules are part of the integration surface wherever concrete function or vector-type families are synthesized from preprocessor parameters.

## Risks
Shared harness files concentrate maintenance risk because a small macro or reference-buffer change can affect many concrete tests simultaneously.

## Test/Build Signals
No explicit DejaGnu directives appear in the file body; behavior is inherited from the including or consuming test context. Successful coverage here requires runtime execution in addition to successful compilation, usually on an AArch64 target, emulator, or simulator configured with the requested extensions.
