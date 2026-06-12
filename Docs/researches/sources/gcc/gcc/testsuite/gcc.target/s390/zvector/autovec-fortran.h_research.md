# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/autovec-fortran.h

## Purpose
This file is a GCC testsuite header fixture named `autovec-fortran.h` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. It is meant to be included by sibling test drivers so shared typedefs, macros, or loop templates stay consistent across multiple target-specific wrappers. It exists to lock down shared autovectorization comparison macros and loop templates reused by sibling tests. The effective testcase surface is macro-generated through AUTOVEC_FORTRAN.

## Important APIs/data structures
- Preprocessor-generated API surface: AUTOVEC_FORTRAN.
- Local macro definitions shaping the testcase: AUTOVEC_FORTRAN.

## Control flow
- The header contributes shared declarations, typedefs, or loop templates; includers provide the actual harness action and target options.

## Dependencies
- This helper header has no standalone harness action; target gating and execution requirements are inherited from whichever sibling tests include it.
- Local macro definitions that shape the testcase: AUTOVEC_FORTRAN.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- As a shared header, its integration surface is primarily textual inclusion into many sibling wrappers rather than standalone compilation.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.
- As a shared header fixture, one edit can fan out into many sibling failures while the header itself provides no standalone signal.

## Test/build signals
- This helper header has no direct harness mode; build signals appear only when including testcases compile or run.
- The main success signal is successful compilation, linking, or execution under the requested target options, with little extra post-processing.
