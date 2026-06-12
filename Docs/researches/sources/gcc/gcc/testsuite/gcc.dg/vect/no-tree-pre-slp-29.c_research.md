# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/no-tree-pre-slp-29.c

## Purpose
This file is a GCC testsuite vectorizer pass-interaction regression for `no-tree-pre-slp-29.c`. It relies on the default `gcc.dg/vect` harness behavior plus whatever `dg-*` directives the file embeds. It encodes a narrow historical vectorizer or pass-interaction behavior directly in a small source file and its inline directives. The visible helper or entrypoint routines are main1, main2, main. Compiler-shaping options include -fno-tree-pre. Target gating requires vect_int.

## Important APIs/data structures
- Functions declared or defined in the file: main1, main2, main.
- Macro fixtures or code generators: N.
- Pragmas influencing optimization or parsing: GCC novector.

## Control flow
Execution pressure flows through main1, main2, main. Visible statement structure includes 2 `if`, 4 `for`, 3 `return`. `#pragma GCC novector` is used to keep setup loops scalar so only the intended kernel is exposed to the vectorizer under test. Failure paths generally terminate through `abort`, turning wrong-code into an immediate runtime failure for `dg-do run` cases. `main` acts as the harness-visible sink that initializes data, invokes the reduced reproducer, and validates the result. Post-compile validation also inspects emitted dumps or assembly via patterns such as vectorized 1 loops, vectorizing stmts using SLP.

## Dependencies
Direct header or fixture dependencies: <stdarg.h>, "tree-vect.h". Target capability gating requires vect_int. Compiler configuration dependencies are selected with -fno-tree-pre. Otherwise the file is mostly self-contained and depends on the `gcc.dg/vect` harness plus the vectorizer and adjacent optimization passes the source pattern activates.

## Integration points
`dg-additional-options` contributes -fno-tree-pre. `dg-require-effective-target` appears 1 time(s) to gate the target or validate final compiler behavior. `dg-final` appears 2 time(s) to gate the target or validate final compiler behavior. Artifact checks scan for patterns such as vectorized 1 loops, vectorizing stmts using SLP. The path `sources/gcc/gcc/testsuite/gcc.dg/vect/no-tree-pre-slp-29.c` participates through the standard `gcc.dg/vect` DejaGnu harness, which compiles or runs the file according to its directives.

## Risks
Target gating indicates architecture, ISA, runtime, or ABI sensitivity. Any scan over dumps or assembly is brittle against pass renaming, formatting churn, and backend spelling changes. The main risk is regression drift in the exact historical vectorizer corner case the reduced reproducer was written to preserve.

## Test/build signals
Build/test signal summary: 80 source lines, 1688 bytes, 1 `dg-additional-options` marker(s), 1 `dg-require-effective-target` marker(s), 2 `dg-final` marker(s), header/include coupling, pragma coverage, artifact scan coverage, vectorization regression coverage.
