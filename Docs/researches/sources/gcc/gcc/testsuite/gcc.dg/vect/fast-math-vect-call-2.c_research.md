# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/fast-math-vect-call-2.c

## Purpose
This file is a GCC testsuite fast-math vectorization regression for `fast-math-vect-call-2.c`. It relies on the default `gcc.dg/vect` harness behavior plus whatever `dg-*` directives the file embeds. It exercises vectorization that is only legal or profitable once relaxed floating-point semantics permit reassociation, if-conversion, widened math calls, or reduction recognition. The visible helper or entrypoint routines are abort, main. Compiler-shaping options include -ffast-math, --param vect-epilogues-nomask=0. Target gating requires vect_double.

## Important APIs/data structures
- Functions declared or defined in the file: abort, main.
- `extern` contracts relied on from the harness or runtime: lrint, abort.
- File-scope objects or declaration anchors: a, b.
- GCC attributes that materially shape optimization behavior: noinline, noclone.
- Pragmas influencing optimization or parsing: GCC novector.

## Control flow
Execution pressure flows through abort, main. Visible statement structure includes 6 `if`, 13 `for`, 2 `return`. `#pragma GCC novector` is used to keep setup loops scalar so only the intended kernel is exposed to the vectorizer under test. Failure paths generally terminate through `abort`, turning wrong-code into an immediate runtime failure for `dg-do run` cases. `main` acts as the harness-visible sink that initializes data, invokes the reduced reproducer, and validates the result. Post-compile validation also inspects emitted dumps or assembly via patterns such as vectorized 1 loops, vectorizing stmts using SLP.

## Dependencies
Direct header or fixture dependencies: "tree-vect.h". Attribute parsing and propagation matter via noinline, noclone. The file expects companion definitions from the harness or runtime for lrint, abort. Target capability gating requires vect_double. Compiler configuration dependencies are selected with -ffast-math, --param vect-epilogues-nomask=0. Otherwise the file is mostly self-contained and depends on the `gcc.dg/vect` harness plus the vectorizer and adjacent optimization passes the source pattern activates.

## Integration points
`dg-additional-options` contributes -ffast-math, --param vect-epilogues-nomask=0. `dg-require-effective-target` appears 1 time(s) to gate the target or validate final compiler behavior. `dg-final` appears 2 time(s) to gate the target or validate final compiler behavior. Artifact checks scan for patterns such as vectorized 1 loops, vectorizing stmts using SLP. The path `sources/gcc/gcc/testsuite/gcc.dg/vect/fast-math-vect-call-2.c` participates through the standard `gcc.dg/vect` DejaGnu harness, which compiles or runs the file according to its directives.

## Risks
Target gating indicates architecture, ISA, runtime, or ABI sensitivity. Any scan over dumps or assembly is brittle against pass renaming, formatting churn, and backend spelling changes. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is regression drift in the exact historical vectorizer corner case the reduced reproducer was written to preserve.

## Test/build signals
Build/test signal summary: 137 source lines, 2806 bytes, 2 `dg-additional-options` marker(s), 1 `dg-require-effective-target` marker(s), 2 `dg-final` marker(s), header/include coupling, attribute coverage, pragma coverage, artifact scan coverage, vectorization regression coverage.
