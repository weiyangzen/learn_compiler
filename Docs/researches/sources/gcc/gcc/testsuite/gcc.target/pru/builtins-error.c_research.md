# Research: sources/gcc/gcc/testsuite/gcc.target/pru/builtins-error.c

## Purpose
- Primary test mode is `assemble` under DejaGnu, so the file's role is to validate target-specific compiler behavior rather than provide reusable program logic.
- The file probes PRU-specific builtin handling, either ensuring constant-folded expansion works or that invalid builtin usage is diagnosed.

## Important APIs/Data Structures
- Primary callable surface in the file: `delay`.
- Defined functions/macros exposed to the test harness include `delay`.

## Control Flow
- The source is intentionally small: one or a few functions form a straight-line probe that gives the backend a stable lowering opportunity to analyze.
- At the harness level the flow is driven by directives: `dg-do assemble`.

## Dependencies
- Depends on the PRU backend and DejaGnu target handling; the test meaning comes from the embedded `dg-options`, `dg-do`, and final scan or size checks.

## Integration Points
- Integration happens at builtin parsing plus backend expansion; the observable result is either missing helper calls or the presence of a precise error.

## Risks
- Because the case is small and target-specific, it can be brittle to backend refactoring that changes exact diagnostics, instruction counts, or dump text without changing user-visible semantics.

## Test/Build Signals
- The main build signal is whether the file compiles/assembles/runs under the stated target constraints without violating any embedded diagnostic expectation.
- Expected diagnostics are part of the pass condition: `dg-error "'__delay_cycles' only takes constant arguments"`.
