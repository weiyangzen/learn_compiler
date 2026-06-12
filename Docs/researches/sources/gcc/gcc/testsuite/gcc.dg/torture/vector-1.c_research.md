# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/vector-1.c

## Purpose
This file is a GCC testsuite vector-lowering regression for `vector-1.c`. It is driven by DejaGnu as a `run` testcase with the compiler contract encoded in inline `dg-*` directives. Top-of-file notes capture intent such as Check that vector extraction works correctly.. It focuses on vector type lowering, builtin shuffle semantics, or permutation canonicalization that previously triggered wrong-code or ICE regressions. The visible entrypoints or helper routines are f1, f2, f3, main. Scenario-shaping compiler options include -msse" { target { i?86-*-* x86_64-*-*, -mabi=altivec" { target { powerpc-*-* powerpc64-*-*.

## Important APIs/data structures
- Functions declared or defined in the file: f1, f2, f3, main.
- Macro fixtures or symbolic constants: vector.
- GCC attributes that materially shape the testcase: vector_size(16) )) int f0(vector int t) { return ((int*)&t)[0]; } int f1(vector int t) { return ((int*)&t)[1]; } int f2(vector int t) { return ((int*)&t)[2]; } int f3(vector int t) { return ((int*)&t)[3]; } int main(void) { vector int a = {0, 1, 2, 3}; if (sizeof(int) != 4) __builtin_exit (0); if (f0(a) != 0) __builtin_abort (); if (f1(a) != 1) __builtin_abort (); if (f2(a) != 2) __builtin_abort (); if (f3(a) != 3) __builtin_abort (); return 0; }.
- GCC builtins referenced directly: __builtin_exit, __builtin_abort.

## Control flow
Execution pressure flows through f1, f2, f3, main. Visible statement structure includes 5 `if`, 1 `for`, 5 `return`. Failure paths generally terminate through `abort`, so any wrong-code manifestation becomes an immediate runtime crash in `dg-do run` mode. `main` acts as the harness-visible sink that sets up inputs, calls the reduced reproducer, and checks the observed result.

## Dependencies
Builtin semantics matter for __builtin_exit, __builtin_abort. Attribute parsing and propagation matter via vector_size(16) )) int f0(vector int t) { return ((int*)&t)[0]; } int f1(vector int t) { return ((int*)&t)[1]; } int f2(vector int t) { return ((int*)&t)[2]; } int f3(vector int t) { return ((int*)&t)[3]; } int main(void) { vector int a = {0, 1, 2, 3}; if (sizeof(int) != 4) __builtin_exit (0); if (f0(a) != 0) __builtin_abort (); if (f1(a) != 1) __builtin_abort (); if (f2(a) != 2) __builtin_abort (); if (f3(a) != 3) __builtin_abort (); return 0; }. Target capability gating requires sse_runtime { target { i?86-*-* x86_64-*-*, vmx_hw { target { powerpc-*-* powerpc64-*-*. Compiler configuration dependencies are selected with -msse" { target { i?86-*-* x86_64-*-*, -mabi=altivec" { target { powerpc-*-* powerpc64-*-*. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg/torture` harness plus the passes exercised by the source pattern.

## Integration points
`dg-do` contributes run. `dg-options` contributes -msse" { target { i?86-*-* x86_64-*-*, -mabi=altivec" { target { powerpc-*-* powerpc64-*-*. `dg-require-effective-target` appears 2 time(s) to gate the target or validate the final artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/vector-1.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Target gating indicates architecture, runtime, or ABI sensitivity. Builtin folding and expansion are central, so front-end or middle-end refactors can change the exact shape this testcase expects. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is regression drift in the exact historical corner case the reduced reproducer was written to preserve.

## Test/build signals
Build/test signal summary: 42 source lines, 976 bytes, 1 `dg-do` marker(s), 2 `dg-options` marker(s), 2 `dg-require-effective-target` marker(s), builtin coverage, attribute coverage.
