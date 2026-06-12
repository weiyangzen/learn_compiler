# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/vector-shuffle1.c

## Purpose
This file is a GCC testsuite vector-lowering regression for `vector-shuffle1.c`. It is driven by DejaGnu as a `run` testcase with the compiler contract encoded in inline `dg-*` directives. Top-of-file notes capture intent such as PR54219. It focuses on vector type lowering, builtin shuffle semantics, or permutation canonicalization that previously triggered wrong-code or ICE regressions. The visible entrypoints or helper routines are abort, f, main.

## Important APIs/data structures
- Functions declared or defined in the file: abort, f, main.
- `extern` contracts relied on from the harness or libc: abort.
- GCC attributes that materially shape the testcase: vector_size(2*sizeof(int.
- GCC builtins referenced directly: __builtin_shuffle.

## Control flow
Execution pressure flows through abort, f, main. Visible statement structure includes 1 `if`, 1 `return`. Failure paths generally terminate through `abort`, so any wrong-code manifestation becomes an immediate runtime crash in `dg-do run` mode. `main` acts as the harness-visible sink that sets up inputs, calls the reduced reproducer, and checks the observed result.

## Dependencies
Builtin semantics matter for __builtin_shuffle. Attribute parsing and propagation matter via vector_size(2*sizeof(int. The file expects companion definitions from the harness, runtime, or libc for abort. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg/torture` harness plus the passes exercised by the source pattern.

## Integration points
`dg-do` contributes run. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/vector-shuffle1.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Builtin folding and expansion are central, so front-end or middle-end refactors can change the exact shape this testcase expects. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is regression drift in the exact historical corner case the reduced reproducer was written to preserve.

## Test/build signals
Build/test signal summary: 21 source lines, 363 bytes, 1 `dg-do` marker(s), builtin coverage, attribute coverage.
