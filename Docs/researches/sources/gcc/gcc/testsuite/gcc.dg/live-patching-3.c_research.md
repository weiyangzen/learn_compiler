# Research: sources/gcc/gcc/testsuite/gcc.dg/live-patching-3.c

## Purpose
This testcase is compiled to probe GCC behavior around `live-patching-3.c`. The small body isolates one compiler transformation, diagnostic path, or backend behavior with minimal noise.

## Important APIs/Data Structures
- function `main()`

## Control Flow
- Primary flow centers on `main`, while the remaining declarations exist mainly to constrain optimization or diagnostics.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O1 -flive-patching -fwhole-program" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-message "'-fwhole-program' is incompatible with '-flive-patching=inline-only-static|inline-clone’" "" {target "*-*-*"} 0 }` adds target gating, final scan checks, or required features.

## Integration Points
- Its main integration point is the GCC testsuite harness invocation for this file.

## Risks
- Because the testcase is intentionally tiny, small optimizer CFG changes can accidentally stop triggering the exact condition the test was written for.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O1 -flive-patching -fwhole-program" }`.
