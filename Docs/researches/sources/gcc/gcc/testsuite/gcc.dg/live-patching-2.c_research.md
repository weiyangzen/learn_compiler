# Research: sources/gcc/gcc/testsuite/gcc.dg/live-patching-2.c

## Purpose
This testcase is compiled to probe GCC behavior around `live-patching-2.c`. The small body isolates one compiler transformation, diagnostic path, or backend behavior with minimal noise.

## Important APIs/Data Structures
- function `main()`

## Control Flow
- Primary flow centers on `main`, while the remaining declarations exist mainly to constrain optimization or diagnostics.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -flive-patching=inline-only-static -flto" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-require-effective-target lto }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-message "sorry, unimplemented: live patching \\(with 'inline-only-static'\\) is not supported with LTO" "-flive-patching and -flto together" { target *-*-* } 0 }` adds target gating, final scan checks, or required features.

## Integration Points
- Its main integration point is the GCC testsuite harness invocation for this file.

## Risks
- Target gating and feature requirements can turn apparent failures into skips, so results depend on the configured DejaGnu environment.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O2 -flive-patching=inline-only-static -flto" }`.
