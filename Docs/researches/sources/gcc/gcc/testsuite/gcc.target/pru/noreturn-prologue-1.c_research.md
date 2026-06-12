# Research: sources/gcc/gcc/testsuite/gcc.target/pru/noreturn-prologue-1.c

## Purpose
- Primary test mode is `assemble` under DejaGnu, so the file's role is to validate target-specific compiler behavior rather than provide reusable program logic.
- The test constrains generated code size, using the text section footprint as the observable contract for backend quality.
- This file stresses backend register allocation or prologue/epilogue formation in an edge case that historically risked illegal stack-pointer or frame-pointer handling.
- Local test commentary indicates intent such as: `Ensure prologues are not generated for noreturn functions.`.

## Important APIs/Data Structures
- Direct builtin surface under test: `__builtin_unreachable`.
- Defined functions/macros exposed to the test harness include `test`.

## Control Flow
- The source is intentionally small: one or a few functions form a straight-line probe that gives the backend a stable lowering opportunity to analyze.
- At the harness level the flow is driven by directives: `dg-do assemble`; `dg-final { object-size text == 0 }`.

## Dependencies
- Depends on the PRU backend and DejaGnu target handling; the test meaning comes from the embedded `dg-options`, `dg-do`, and final scan or size checks.
- Compilation options are part of the dependency surface: `dg-options "-Os"`.

## Integration Points
- It integrates with late backend passes such as reload/LRA and prologue generation, not just instruction selection.
- Builtin expansion is the critical integration seam between the C front end, target hooks, and final machine description patterns.

## Risks
- A backend rename, builtin signature change, or different expansion path would break the test even if surrounding C syntax remains valid.

## Test/Build Signals
- A passing run requires the assembled text size to stay within the encoded bound, which makes backend growth directly visible.
