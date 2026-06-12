# Research: sources/gcc/gcc/testsuite/gcc.target/i386/excess-precision-11.c

## Purpose
This file is a targeted GCC i386 testsuite case. It exercises a narrow x86 frontend, optimizer, ABI, or backend behavior and records the expected outcome through DejaGnu directives embedded in the source.

## Important APIs/Data Structures
- No local function bodies are defined in this file; it works through data declarations, macros, or included templates.

## Control Flow
Local control flow is minimal or absent. The test primarily relies on declarations, global data, macros, and compiler side effects rather than an explicit in-file execution path.

## Dependencies
- Compiler options: `-std=c23 -pedantic-errors -mfpmath=387 -fexcess-precision=standard`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.

## Risks
- The test is narrowly targeted, so small backend or ABI adjustments can invalidate its assumptions even when broader functionality still works.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-std=c23 -pedantic-errors -mfpmath=387 -fexcess-precision=standard`
