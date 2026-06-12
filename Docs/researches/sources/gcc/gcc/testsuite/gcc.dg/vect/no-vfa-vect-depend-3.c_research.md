# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/no-vfa-vect-depend-3.c

## Purpose
This file is a GCC testsuite vectorization regression isolated from value-flow aliasing for `no-vfa-vect-depend-3.c`. It relies on the default `gcc.dg/vect` harness behavior plus whatever `dg-*` directives the file embeds. It removes value-flow alias support from the equation, forcing dependence analysis and access grouping to stand on the reduced source pattern alone. The visible helper or entrypoint routines are main. Compiler-shaping options include --param vect-max-version-for-alias-checks=0. Target gating requires vect_int.

## Important APIs/data structures
- Functions declared or defined in the file: main.
- Macro fixtures or code generators: N.
- File-scope objects or declaration anchors: N.
- GCC attributes that materially shape optimization behavior: noinline.
- Pragmas influencing optimization or parsing: GCC novector.

## Control flow
Execution pressure flows through main. Visible statement structure includes 11 `if`, 12 `for`, 2 `switch`, 2 `return`. `#pragma GCC novector` is used to keep setup loops scalar so only the intended kernel is exposed to the vectorizer under test. Failure paths generally terminate through `abort`, turning wrong-code into an immediate runtime failure for `dg-do run` cases. `main` acts as the harness-visible sink that initializes data, invokes the reduced reproducer, and validates the result. Post-compile validation also inspects emitted dumps or assembly via patterns such as vectorized 1 loops, dependence distance negative.

## Dependencies
Direct header or fixture dependencies: <stdarg.h>, "tree-vect.h". Attribute parsing and propagation matter via noinline. Target capability gating requires vect_int. Compiler configuration dependencies are selected with --param vect-max-version-for-alias-checks=0. Otherwise the file is mostly self-contained and depends on the `gcc.dg/vect` harness plus the vectorizer and adjacent optimization passes the source pattern activates.

## Integration points
`dg-additional-options` contributes --param vect-max-version-for-alias-checks=0. `dg-require-effective-target` appears 1 time(s) to gate the target or validate final compiler behavior. `dg-final` appears 2 time(s) to gate the target or validate final compiler behavior. Artifact checks scan for patterns such as vectorized 1 loops, dependence distance negative. The path `sources/gcc/gcc/testsuite/gcc.dg/vect/no-vfa-vect-depend-3.c` participates through the standard `gcc.dg/vect` DejaGnu harness, which compiles or runs the file according to its directives.

## Risks
Target gating indicates architecture, ISA, runtime, or ABI sensitivity. Any scan over dumps or assembly is brittle against pass renaming, formatting churn, and backend spelling changes. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is regression drift in the exact historical vectorizer corner case the reduced reproducer was written to preserve.

## Test/build signals
Build/test signal summary: 188 source lines, 3224 bytes, 1 `dg-additional-options` marker(s), 1 `dg-require-effective-target` marker(s), 2 `dg-final` marker(s), header/include coupling, attribute coverage, pragma coverage, artifact scan coverage, vectorization regression coverage.
