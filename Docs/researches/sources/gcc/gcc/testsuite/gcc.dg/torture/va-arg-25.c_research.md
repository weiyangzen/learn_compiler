# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/va-arg-25.c

## Purpose
This file is a GCC testsuite varargs lowering regression for `va-arg-25.c`. It is driven by DejaGnu as a `run` testcase with the compiler contract encoded in inline `dg-*` directives. Top-of-file notes capture intent such as Varargs and vectors!. It focuses on varargs expansion and ABI-correct retrieval of arguments with the right size, alignment, and promotion behavior. The visible entrypoints or helper routines are memcmp, foo, main. Scenario-shaping compiler options include -msse" { target { i?86-*-* x86_64-*-*, -mabi=altivec -maltivec" { target { powerpc-*-* powerpc64-*-*.

## Important APIs/data structures
- Functions declared or defined in the file: memcmp, foo, main.
- `extern` contracts relied on from the harness or libc: memcmp.
- Macro fixtures or symbolic constants: vector.
- GCC attributes that materially shape the testcase: vector_size(16.

## Control flow
Execution pressure flows through memcmp, foo, main. Visible statement structure includes 4 `if`, 1 `return`. Failure paths generally terminate through `abort`, so any wrong-code manifestation becomes an immediate runtime crash in `dg-do run` mode. `main` acts as the harness-visible sink that sets up inputs, calls the reduced reproducer, and checks the observed result.

## Dependencies
Direct header dependencies: <stdarg.h>, <stdlib.h>, <limits.h>. Attribute parsing and propagation matter via vector_size(16. The file expects companion definitions from the harness, runtime, or libc for memcmp. Target capability gating requires sse_runtime { target { i?86-*-* x86_64-*-*, vmx_hw { target { powerpc-*-* powerpc64-*-*. Compiler configuration dependencies are selected with -msse" { target { i?86-*-* x86_64-*-*, -mabi=altivec -maltivec" { target { powerpc-*-* powerpc64-*-*. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg/torture` harness plus the passes exercised by the source pattern.

## Integration points
`dg-do` contributes run. `dg-options` contributes -msse" { target { i?86-*-* x86_64-*-*, -mabi=altivec -maltivec" { target { powerpc-*-* powerpc64-*-*. `dg-require-effective-target` appears 2 time(s) to gate the target or validate the final artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/va-arg-25.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Target gating indicates architecture, runtime, or ABI sensitivity. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is regression drift in the exact historical corner case the reduced reproducer was written to preserve.

## Test/build signals
Build/test signal summary: 46 source lines, 1156 bytes, 1 `dg-do` marker(s), 2 `dg-options` marker(s), 2 `dg-require-effective-target` marker(s), header/include coupling, attribute coverage.
