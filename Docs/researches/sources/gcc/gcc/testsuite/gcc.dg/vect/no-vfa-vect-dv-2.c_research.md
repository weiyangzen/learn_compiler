# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/no-vfa-vect-dv-2.c

## Purpose
This file is a GCC testsuite vectorization regression isolated from value-flow aliasing for `no-vfa-vect-dv-2.c`. It relies on the default `gcc.dg/vect` harness behavior plus whatever `dg-*` directives the file embeds. Top-of-file notes capture intent such as Disabling epilogues until we find a better way to deal with scans.. It removes value-flow alias support from the equation, forcing dependence analysis and access grouping to stand on the reduced source pattern alone. The visible helper or entrypoint routines are main. Compiler-shaping options include --param vect-epilogues-nomask=0 --param vect-max-version-for-alias-checks=0. Target gating requires vect_int.

## Important APIs/data structures
- Functions declared or defined in the file: main.
- `extern` contracts relied on from the harness or runtime: abort.
- Macro fixtures or code generators: N, MAX.
- Pragmas influencing optimization or parsing: GCC novector.

## Control flow
Execution pressure flows through main. Visible statement structure includes 3 `if`, 8 `for`, 1 `return`. `#pragma GCC novector` is used to keep setup loops scalar so only the intended kernel is exposed to the vectorizer under test. Failure paths generally terminate through `abort`, turning wrong-code into an immediate runtime failure for `dg-do run` cases. `main` acts as the harness-visible sink that initializes data, invokes the reduced reproducer, and validates the result. Post-compile validation also inspects emitted dumps or assembly via patterns such as vectorized 3 loops.

## Dependencies
Direct header or fixture dependencies: <stdarg.h>, "tree-vect.h". The file expects companion definitions from the harness or runtime for abort. Target capability gating requires vect_int. Compiler configuration dependencies are selected with --param vect-epilogues-nomask=0 --param vect-max-version-for-alias-checks=0. Otherwise the file is mostly self-contained and depends on the `gcc.dg/vect` harness plus the vectorizer and adjacent optimization passes the source pattern activates.

## Integration points
`dg-additional-options` contributes --param vect-epilogues-nomask=0 --param vect-max-version-for-alias-checks=0. `dg-require-effective-target` appears 1 time(s) to gate the target or validate final compiler behavior. `dg-final` appears 1 time(s) to gate the target or validate final compiler behavior. Artifact checks scan for patterns such as vectorized 3 loops. The path `sources/gcc/gcc/testsuite/gcc.dg/vect/no-vfa-vect-dv-2.c` participates through the standard `gcc.dg/vect` DejaGnu harness, which compiles or runs the file according to its directives.

## Risks
Target gating indicates architecture, ISA, runtime, or ABI sensitivity. Any scan over dumps or assembly is brittle against pass renaming, formatting churn, and backend spelling changes. The main risk is regression drift in the exact historical vectorizer corner case the reduced reproducer was written to preserve.

## Test/build signals
Build/test signal summary: 80 source lines, 1350 bytes, 1 `dg-additional-options` marker(s), 1 `dg-require-effective-target` marker(s), 1 `dg-final` marker(s), header/include coupling, pragma coverage, artifact scan coverage, vectorization regression coverage.
