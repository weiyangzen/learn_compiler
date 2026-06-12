# Research: sources/gcc/gcc/testsuite/gcc.target/pru/lmbd.c

## Purpose
- The file targets PRU bit-manipulation expansion, checking that the backend recognizes and lowers a specific scalar idiom or builtin efficiently.
- Local test commentary indicates intent such as: `Test LMBD builtin.`; `-O1 in the options is significant. Without it zero_extend operation may not be optimized.`.

## Important APIs/Data Structures
- Primary callable surface in the file: `test_lmbd`.
- Defined functions/macros exposed to the test harness include `test_lmbd`.

## Control Flow
- The source is intentionally small: one or a few functions form a straight-line probe that gives the backend a stable lowering opportunity to analyze.
- At the harness level the flow is driven by directives: `dg-final { scan-assembler "lmbd\\tr14, r14.w1, r14.b0" }`.

## Dependencies
- Depends on the PRU backend and DejaGnu target handling; the test meaning comes from the embedded `dg-options`, `dg-do`, and final scan or size checks.
- Compilation options are part of the dependency surface: `dg-options "-O1"`.

## Integration Points
- The file plugs into the GCC testsuite harness, where `dg-*` directives define compile/run mode, target gating, and the post-build assertions to evaluate.

## Risks
- Because the case is small and target-specific, it can be brittle to backend refactoring that changes exact diagnostics, instruction counts, or dump text without changing user-visible semantics.

## Test/Build Signals
- Final assembler scans act as the backend acceptance condition for the compile/assemble stage.
