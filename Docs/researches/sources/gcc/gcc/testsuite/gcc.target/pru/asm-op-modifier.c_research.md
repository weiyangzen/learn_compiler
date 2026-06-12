# Research: sources/gcc/gcc/testsuite/gcc.target/pru/asm-op-modifier.c

## Purpose
- Primary test mode is `compile` under DejaGnu, so the file's role is to validate target-specific compiler behavior rather than provide reusable program logic.
- This PRU test validates inline-assembly operand modifier handling, so the observable contract is the backend's printed asm form rather than runtime behavior.
- Local test commentary indicates intent such as: `Test ASM operand modifiers.`.

## Important APIs/Data Structures
- Direct builtin surface under test: `__builtin_offsetof`.
- Defined functions/macros exposed to the test harness include `test_const_int`, `test_sym`.

## Control Flow
- The source is intentionally small: one or a few functions form a straight-line probe that gives the backend a stable lowering opportunity to analyze.
- At the harness level the flow is driven by directives: `dg-do compile`; `dg-final { scan-assembler "# printing 7 and -5" }`; `dg-final { scan-assembler "# outputting g and test_sym" }`.

## Dependencies
- Depends on the PRU backend and DejaGnu target handling; the test meaning comes from the embedded `dg-options`, `dg-do`, and final scan or size checks.
- Compilation options are part of the dependency surface: `dg-options "-O1"`.

## Integration Points
- It integrates with GCC's inline-asm operand printer for PRU constraints and modifiers.
- Builtin expansion is the critical integration seam between the C front end, target hooks, and final machine description patterns.

## Risks
- A backend rename, builtin signature change, or different expansion path would break the test even if surrounding C syntax remains valid.

## Test/Build Signals
- Final assembler scans act as the backend acceptance condition for the compile/assemble stage.
