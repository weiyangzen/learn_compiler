# Research: sources/gcc/gcc/testsuite/gcc.target/pru/mabi-ti-8.c

## Purpose
- Primary test mode is `assemble` under DejaGnu, so the file's role is to validate target-specific compiler behavior rather than provide reusable program logic.
- This file checks PRU TI ABI restrictions or calling-convention details under `-mabi=ti`, often by confirming that unsupported constructs are rejected explicitly.
- Local test commentary indicates intent such as: `Test TI ABI unsupported constructs`.

## Important APIs/Data Structures
- Primary callable surface in the file: `test1`, `test2`, `test2a`, `test3`.
- Defined functions/macros exposed to the test harness include `test1`, `test2`, `test2a`, `test3`.

## Control Flow
- The source is intentionally small: one or a few functions form a straight-line probe that gives the backend a stable lowering opportunity to analyze.
- At the harness level the flow is driven by directives: `dg-do assemble`.

## Dependencies
- Depends on the PRU backend and DejaGnu target handling; the test meaning comes from the embedded `dg-options`, `dg-do`, and final scan or size checks.
- Compilation options are part of the dependency surface: `dg-options "-O1 -mabi=ti"`.

## Integration Points
- It integrates with the PRU ABI implementation and the frontend diagnostic path that validates TI ABI constraints before or during lowering.

## Risks
- ABI policy changes can invalidate both expected diagnostics and low-level code-size assumptions.

## Test/Build Signals
- The main build signal is whether the file compiles/assembles/runs under the stated target constraints without violating any embedded diagnostic expectation.
- Expected diagnostics are part of the pass condition: `dg-error "bit-fields not supported with '-mabi=ti' option"`; `dg-error "bit-fields not supported with '-mabi=ti' option"`; `dg-error "bit-fields not supported with '-mabi=ti' option"`; `dg-error "bit-fields not supported with '-mabi=ti' option"`.
