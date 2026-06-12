# Research: sources/gcc/gcc/testsuite/gcc.target/pru/builtins-1.c

## Purpose
- Primary test mode is `compile` under DejaGnu, so the file's role is to validate target-specific compiler behavior rather than provide reusable program logic.
- The file probes PRU-specific builtin handling, either ensuring constant-folded expansion works or that invalid builtin usage is diagnosed.

## Important APIs/Data Structures
- Primary callable surface in the file: `delay0`, `delay1`, `delay2`, `delay3`, `delay_1`, `delay_2`, `delay_3`.
- Defined functions/macros exposed to the test harness include `delay0`, `delay1`, `delay2`, `delay3`, `delay_1`, `delay_2`, `delay_3`.

## Control Flow
- The source is intentionally small: one or a few functions form a straight-line probe that gives the backend a stable lowering opportunity to analyze.
- At the harness level the flow is driven by directives: `dg-do compile`; `dg-final { scan-assembler-not "__delay_cycles" }`.

## Dependencies
- Depends on the PRU backend and DejaGnu target handling; the test meaning comes from the embedded `dg-options`, `dg-do`, and final scan or size checks.

## Integration Points
- Integration happens at builtin parsing plus backend expansion; the observable result is either missing helper calls or the presence of a precise error.

## Risks
- Because the case is small and target-specific, it can be brittle to backend refactoring that changes exact diagnostics, instruction counts, or dump text without changing user-visible semantics.

## Test/Build Signals
- Negative assembler scans matter here: the test is not only asking for correct output, but also forbidding less desirable instructions or helper calls.
- Final assembler scans act as the backend acceptance condition for the compile/assemble stage.
