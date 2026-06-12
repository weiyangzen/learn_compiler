# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/adr_5_run.c

## Purpose
Runtime harness that exercises the companion test under real SVE hardware, computes expected results from scalar logic, and aborts on any mismatch.

## Important APIs/Data Structures
- Macros/template machinery: N, TEST_LOOP.
- Functions under test: main.
- Key attributes: optimize (1.
- Local source/header dependencies from the allowed set: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/adr_5.c.

## Control Flow
- The file initializes test data in `main`, invokes the included companion routine(s), recomputes the expected scalar result, and calls `__builtin_abort()` on the first mismatch.
- Execution depends on directly including the companion source file (sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/adr_5.c), so the runtime harness validates the exact implementation compiled in the same translation unit.

## Dependencies
- Includes: adr_5.c.
- DejaGnu contract: dg-options "-O2 -ftree-vectorize".
- Companion linkage within the allowed set: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/adr_5.c.
- Build behavior depends on GCC vectorization passes being enabled via `-ftree-vectorize`.
- Runtime execution depends on the `aarch64_sve_hw` target selector providing real SVE hardware in the testsuite.

## Integration Points
- Integrates with `sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/adr_5.c` by including or logically pairing with it, turning a code-generation kernel into a runtime-checked test.

## Risks
- Runtime coverage is only as strong as the chosen test data; edge cases outside the seeded arrays may still escape detection.
- Hardware-only execution means failures can be target-environment specific and may not reproduce on non-SVE hosts.

## Test/Build Signals
- Primary mode: `run { target aarch64_sve_hw`.
- Build flags: `-O2 -ftree-vectorize`.
- Passing requires execution on an SVE-capable AArch64 target selected by the testsuite.
