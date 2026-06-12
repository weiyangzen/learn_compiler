# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/vector-2.c

## Purpose
This file is a GCC testsuite vector-lowering regression for `vector-2.c`. It is driven by DejaGnu as a `run` testcase with the compiler contract encoded in inline `dg-*` directives. Top-of-file notes capture intent such as Check that vector insertion works correctly.. It focuses on vector type lowering, builtin shuffle semantics, or permutation canonicalization that previously triggered wrong-code or ICE regressions. The visible entrypoints or helper routines are f0, f1, f2, f3, main. Scenario-shaping compiler options include -msse" { target { i?86-*-* x86_64-*-*, -mabi=altivec" { target { powerpc-*-* powerpc64-*-*.

## Important APIs/data structures
- Functions declared or defined in the file: f0, f1, f2, f3, main.
- `extern` contracts relied on from the harness or libc: memcmp.
- Macro fixtures or symbolic constants: vector.
- GCC attributes that materially shape the testcase: vector_size(16) )) extern int memcmp (const void *, const void *, __SIZE_TYPE__); vector int f0(vector int t, int a) { ((int*)&t)[0] = a; return t; } vector int f1(vector int t, int a) { ((int*)&t)[1] = a; return t; } vector int f2(vector int t, int a) { ((int*)&t)[2] = a; return t; } vector int f3(vector int t, int a) { ((int*)&t)[3] = a; return t; } int main(void) { vector int a = {0, 0, 0, 0}; vector int b = {1, 0, 0, 0}; vector int c = {0, 1, 0, 0}; vector int d = {0, 0, 1, 0}; vector int e = {0, 0, 0, 1}; vector int a0; a0 = f0(a, 1); if (memcmp (&a0, &b, sizeof(a0))) __builtin_abort (); a0 = f1(a, 1); if (memcmp (&a0, &c, sizeof(a0))) __builtin_abort (); a0 = f2(a, 1); if (memcmp (&a0, &d, sizeof(a0))) __builtin_abort (); a0 = f3(a, 1); if (memcmp (&a0, &e, sizeof(a0))) __builtin_abort (); return 0; }.
- GCC builtins referenced directly: __builtin_abort.

## Control flow
Execution pressure flows through f0, f1, f2, f3, main. Visible statement structure includes 4 `if`, 5 `return`. Failure paths generally terminate through `abort`, so any wrong-code manifestation becomes an immediate runtime crash in `dg-do run` mode. `main` acts as the harness-visible sink that sets up inputs, calls the reduced reproducer, and checks the observed result.

## Dependencies
Builtin semantics matter for __builtin_abort. Attribute parsing and propagation matter via vector_size(16) )) extern int memcmp (const void *, const void *, __SIZE_TYPE__); vector int f0(vector int t, int a) { ((int*)&t)[0] = a; return t; } vector int f1(vector int t, int a) { ((int*)&t)[1] = a; return t; } vector int f2(vector int t, int a) { ((int*)&t)[2] = a; return t; } vector int f3(vector int t, int a) { ((int*)&t)[3] = a; return t; } int main(void) { vector int a = {0, 0, 0, 0}; vector int b = {1, 0, 0, 0}; vector int c = {0, 1, 0, 0}; vector int d = {0, 0, 1, 0}; vector int e = {0, 0, 0, 1}; vector int a0; a0 = f0(a, 1); if (memcmp (&a0, &b, sizeof(a0))) __builtin_abort (); a0 = f1(a, 1); if (memcmp (&a0, &c, sizeof(a0))) __builtin_abort (); a0 = f2(a, 1); if (memcmp (&a0, &d, sizeof(a0))) __builtin_abort (); a0 = f3(a, 1); if (memcmp (&a0, &e, sizeof(a0))) __builtin_abort (); return 0; }. The file expects companion definitions from the harness, runtime, or libc for memcmp. Target capability gating requires sse_runtime { target { i?86-*-* x86_64-*-*, vmx_hw { target { powerpc-*-* powerpc64-*-*. Compiler configuration dependencies are selected with -msse" { target { i?86-*-* x86_64-*-*, -mabi=altivec" { target { powerpc-*-* powerpc64-*-*. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg/torture` harness plus the passes exercised by the source pattern.

## Integration points
`dg-do` contributes run. `dg-options` contributes -msse" { target { i?86-*-* x86_64-*-*, -mabi=altivec" { target { powerpc-*-* powerpc64-*-*. `dg-require-effective-target` appears 2 time(s) to gate the target or validate the final artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/vector-2.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Target gating indicates architecture, runtime, or ABI sensitivity. Builtin folding and expansion are central, so front-end or middle-end refactors can change the exact shape this testcase expects. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is regression drift in the exact historical corner case the reduced reproducer was written to preserve.

## Test/build signals
Build/test signal summary: 54 source lines, 1291 bytes, 1 `dg-do` marker(s), 2 `dg-options` marker(s), 2 `dg-require-effective-target` marker(s), builtin coverage, attribute coverage.
