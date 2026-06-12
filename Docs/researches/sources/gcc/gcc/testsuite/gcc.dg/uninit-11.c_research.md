# Research: sources/gcc/gcc/testsuite/gcc.dg/uninit-11.c

## Purpose
This file is an uninitialized-variable warning regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It is centered on positive test for uninitialized variables..

## Important APIs/data structures
Defined functions or entrypoints: `f1`, `f2`, `f3`, `f4`, `f5`.

## Control flow
The primary definitions are `f1`, `f2`, `f3`, `f4`, `f5`. Conditional branches distinguish expected and regressed compiler behavior. Loops are present, keeping values live across iterations and exercising dataflow through backedges.

## Dependencies
The file is mostly self-contained and depends more on the DejaGnu harness and GCC options than on project-local code.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. Front-end or warning integration matters because the testcase asserts specific diagnostics or the absence of bogus ones. There is no standalone harness entrypoint; the compiler pipeline itself is the subject under test.

## Risks
Uninitialized-warning tests are brittle because tiny dataflow or optimization changes can flip whether GCC sees a path as provably initialized.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `compile`; `dg-options`: `"-O -Wuninitialized"`; `dg-warning`: `"is used" "unconditional"`, `"may be used" "conditional"`; `dg-bogus`: `"uninitialized" "parameter"`, `"uninitialized" "easy if"`, `"uninitialized" "easy loop"`.
