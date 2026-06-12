# Research: sources/gcc/gcc/testsuite/gcc.target/pru/bitop-di.c

## Purpose
- Primary test mode is `compile` under DejaGnu, so the file's role is to validate target-specific compiler behavior rather than provide reusable program logic.
- The file targets PRU bit-manipulation expansion, checking that the backend recognizes and lowers a specific scalar idiom or builtin efficiently.
- Local test commentary indicates intent such as: `64-bit logical bit operations.`.

## Important APIs/Data Structures
- Primary callable surface in the file: `test_xor_di`, `test_and_di`, `test_ior_di`.
- Defined functions/macros exposed to the test harness include `test_xor_di`, `test_and_di`, `test_ior_di`.

## Control Flow
- The source is intentionally small: one or a few functions form a straight-line probe that gives the backend a stable lowering opportunity to analyze.
- At the harness level the flow is driven by directives: `dg-do compile`; `dg-final { scan-assembler "xor\\tr14, r14, r16" }`; `dg-final { scan-assembler "and\\tr14, r14, r16" }`; `dg-final { scan-assembler "or\\tr14, r14, r16" }`.

## Dependencies
- Depends on the PRU backend and DejaGnu target handling; the test meaning comes from the embedded `dg-options`, `dg-do`, and final scan or size checks.
- Compilation options are part of the dependency surface: `dg-options "-O1"`.

## Integration Points
- The file plugs into the GCC testsuite harness, where `dg-*` directives define compile/run mode, target gating, and the post-build assertions to evaluate.

## Risks
- Because the case is small and target-specific, it can be brittle to backend refactoring that changes exact diagnostics, instruction counts, or dump text without changing user-visible semantics.

## Test/Build Signals
- Final assembler scans act as the backend acceptance condition for the compile/assemble stage.
