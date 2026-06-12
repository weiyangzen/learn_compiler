# Research: sources/gcc/gcc/testsuite/gcc.target/pru/loop-asm.c

## Purpose
- Primary test mode is `compile` under DejaGnu, so the file's role is to validate target-specific compiler behavior rather than provide reusable program logic.
- This PRU loop test exercises backend generation of loop forms, short branches, or hardware loop idioms for a specific induction-variable width and control pattern.
- Local test commentary indicates intent such as: `Test that LOOP will not be generated when body contains asm statement`; `-O1 in the options is significant. Without it do-loop will not be run.`.

## Important APIs/Data Structures
- Primary callable surface in the file: `test_loop`.
- Defined functions/macros exposed to the test harness include `test_loop`.

## Control Flow
- The function body is dominated by a compact loop kernel so the backend's branch formation and induction updates are the main observable behaviors.
- At the harness level the flow is driven by directives: `dg-do compile`; `dg-final { scan-assembler-not "loop\t.\+" }`.

## Dependencies
- Depends on the PRU backend and DejaGnu target handling; the test meaning comes from the embedded `dg-options`, `dg-do`, and final scan or size checks.
- Compilation options are part of the dependency surface: `dg-options "-O1 -mloop"`.

## Integration Points
- The file integrates with PRU branch-range handling and loop optimizations, often through assembly scans or size caps rather than runtime assertions.

## Risks
- Because the case is small and target-specific, it can be brittle to backend refactoring that changes exact diagnostics, instruction counts, or dump text without changing user-visible semantics.

## Test/Build Signals
- Negative assembler scans matter here: the test is not only asking for correct output, but also forbidding less desirable instructions or helper calls.
- Final assembler scans act as the backend acceptance condition for the compile/assemble stage.
