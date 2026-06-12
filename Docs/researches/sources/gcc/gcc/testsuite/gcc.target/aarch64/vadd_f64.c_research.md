# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vadd_f64.c

## Purpose
This file exists to test vadd works correctly. It is a GCC AArch64 testsuite case under the `aarch64_general` family and uses the DejaGnu harness to lock in code-generation or runtime behavior for `vadd_f64`.

## Important APIs/Data Structures
Headers/helper units: `<arm_neon.h>` Key intrinsic calls: `vadd_f64` Test macros/templates: `TEST` Locally defined macros: `TESTA0`, `TESTA1`, `TESTA2`, `TESTA3`, `TESTA4`, `TESTA5`, `TESTB0`, `TESTB1` Locally defined entry points/helpers: `TEST`

## Control Flow
This is a runtime test: `main` or a small helper sequence constructs inputs, invokes the code under test, and aborts if lane values or scalar results do not match the expected behavior. Any surrounding target predicates in `dg-do run` gate execution to hardware or simulator configurations that can actually execute the generated code. Named functions involved in that flow include `TEST`. Macro expansion is part of the control path through `TEST`, which lets one source exercise many type or opcode variants without hand-writing every wrapper.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `<arm_neon.h>`.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression. Runtime cases are sensitive to target availability and can fail for environment reasons such as missing hardware support, simulator differences, or ABI mismatches rather than a true compiler bug.

## Test/Build Signals
Harness directives: `dg-do run`; `dg-options "--save-temps"`; `dg-final { scan-assembler-times "fadd\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 6 }`. Code-level signal comes from the presence of `TEST`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `Test vadd works correctly.` | `2^54, double has 53 significand bits` | `according to Double-precision floating-point format.`.
