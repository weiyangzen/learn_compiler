# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vldi-2.c

## Purpose
This compile-only testcase verifies GCC’s constant materialization strategy for LSX vector literals that should be lowered to `vldi`. Rather than executing code, it checks generated assembly for specific immediate encodings across several representable vector patterns.

## Important APIs/data structures
- Macros `TEST_V8I16`, `TEST_V4I32`, `TEST_V4I32_2`, `TEST_V2I64`: generate tiny functions that assign compile-time vector constants.
- Vector typedefs `v8i16`, `v4i32`, `v2i64` from `<lsxintrin.h>`.
- DejaGNU `scan-assembler-times` directives: assert that each generated function contains exactly one matching `vldi` sequence with the expected encoded immediate.

## Control flow
There is no `main`. The file expands macros into a series of small functions, each writing a constant vector to an output pointer. After each function definition, a DejaGNU directive matches the corresponding assembly region and verifies that GCC used `vldi` with the expected encoded immediate value. The comments document the immediate encoding class being targeted.

## Dependencies
- `<lsxintrin.h>` for LSX vector typedefs.
- DejaGNU directives `dg-do compile`, `dg-options "-O2 -mlasx"`, and repeated `scan-assembler-times` checks.

## Integration points
This file integrates with the GCC code-generation testsuite rather than the runtime correctness harness. It checks the compiler’s instruction selection and constant-lowering logic, especially the mapping from recognizable vector constants to compact `vldi` encodings.

## Risks
- It is tightly coupled to exact assembler output, so benign backend changes in formatting or instruction choice could require updating the scan patterns.
- The file uses `-mlasx` even though the constants are described through LSX vector typedefs; that is intentional for backend coverage but slightly counterintuitive to a casual reader.
- It validates selected encoding classes only, not the full `vldi` immediate space.

## Test/build signals
- Build signal is primary: the test passes only if compilation succeeds and every `scan-assembler-times` directive matches exactly once.
- There is no runtime signal.
- The comments plus regex checks make this file a strong targeted regression detector for `vldi` constant encoding in the backend.
