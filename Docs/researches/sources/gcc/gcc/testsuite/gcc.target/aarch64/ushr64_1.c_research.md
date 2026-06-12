# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/ushr64_1.c

## Purpose
This file exists to test logical SIMD shift works correctly. It is a GCC AArch64 testsuite case under the `aarch64_general` family and uses the DejaGnu harness to lock in code-generation or runtime behavior for `ushr64_1`.

## Important APIs/Data Structures
Headers/helper units: `"arm_neon.h"` Key intrinsic calls: `vget_lane_u64`, `vshr_n_u64`, `vshrd_n_u64`, `vcreate_u64` Visible vector/scalar types: `uint64_t` Locally defined entry points/helpers: `test_vshr_n_u64_64`, `test_vshr_n_u64_4`, `test_vshr_n_u64_0`, `test_vshrd_n_u64_64`, `test_vshrd_n_u64_4`, `test_vshrd_n_u64_0`, `main`

## Control Flow
This is a runtime test: `main` or a small helper sequence constructs inputs, invokes the code under test, and aborts if lane values or scalar results do not match the expected behavior. Any surrounding target predicates in `dg-do run` gate execution to hardware or simulator configurations that can actually execute the generated code. Named functions involved in that flow include `test_vshr_n_u64_64`, `test_vshr_n_u64_4`, `test_vshr_n_u64_0`, `test_vshrd_n_u64_64`, `test_vshrd_n_u64_4`, `test_vshrd_n_u64_0`, `main`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `"arm_neon.h"`.

## Integration Points
It relies on shared `.x`/`.h` support files for reusable helper code, macros, or common expectations, tying this case into a broader target-specific test family. Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression. Runtime cases are sensitive to target availability and can fail for environment reasons such as missing hardware support, simulator differences, or ABI mismatches rather than a true compiler bug.

## Test/Build Signals
Harness directives: `dg-do run`; `dg-options "--save-temps"`; `dg-final { (scan-assembler-times "ushr\\td\[0-9\]+, d\[0-9\]+, 4" 2)  || \
   (scan-assembler-times "lsr\\tx\[0-9\]+, x\[0-9\]+, 4" 2) }`; `dg-final { scan-assembler-not "ushr\\td\[0-9\]+, d\[0-9\]+, 0" }`. Code-level signal comes from the presence of `test_vshr_n_u64_64`, `test_vshr_n_u64_4`, `test_vshr_n_u64_0`, `test_vshrd_n_u64_64`, `test_vshrd_n_u64_4`, `test_vshrd_n_u64_0`, `main`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `Test logical SIMD shift works correctly.` | `(scan-assembler-times "lsr\\tx\[0-9\]+, x\[0-9\]+, 4" 2) } }` | `Testing vshr_n_u64.`.
