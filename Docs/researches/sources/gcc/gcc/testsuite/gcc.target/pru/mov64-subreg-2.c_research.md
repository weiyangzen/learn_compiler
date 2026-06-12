# Research: sources/gcc/gcc/testsuite/gcc.target/pru/mov64-subreg-2.c

## Purpose
- Primary test mode is `assemble` under DejaGnu, so the file's role is to validate target-specific compiler behavior rather than provide reusable program logic.
- The test constrains generated code size, using the text section footprint as the observable contract for backend quality.
- The file focuses on PRU 64-bit scalar support implemented on a narrower machine model, so it is checking multiword expansion quality and correctness.

## Important APIs/Data Structures
- Primary callable surface in the file: `test`.
- Defined functions/macros exposed to the test harness include `test`.

## Control Flow
- The source is intentionally small: one or a few functions form a straight-line probe that gives the backend a stable lowering opportunity to analyze.
- At the harness level the flow is driven by directives: `dg-do assemble`; `dg-final { object-size text == 12 }`.

## Dependencies
- Depends on the PRU backend and DejaGnu target handling; the test meaning comes from the embedded `dg-options`, `dg-do`, and final scan or size checks.
- Compilation options are part of the dependency surface: `dg-options "-Os"`.

## Integration Points
- The file plugs into the GCC testsuite harness, where `dg-*` directives define compile/run mode, target gating, and the post-build assertions to evaluate.

## Risks
- Multiword patterns are sensitive to register allocation and combine decisions; small backend changes can alter both code size and legality.

## Test/Build Signals
- A passing run requires the assembled text size to stay within the encoded bound, which makes backend growth directly visible.
