# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/torture/simd-abi-2.c

## Purpose
This file exists to clobber all fp/simd regs and verify that the correct ones are saved. It is a GCC AArch64 testsuite case under the `torture` family and uses the DejaGnu harness to lock in code-generation or runtime behavior for `simd-abi-2`.

## Important APIs/Data Structures
Locally defined entry points/helpers: `f`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `f`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-final { scan-assembler {\sstp\td8, d9} }`; `dg-final { scan-assembler {\sstp\td10, d11} }`; `dg-final { scan-assembler {\sstp\td12, d13} }`; `dg-final { scan-assembler {\sstp\td14, d15} }`; `dg-final { scan-assembler {\sldp\td8, d9} }`; `dg-final { scan-assembler {\sldp\td10, d11} }`; `dg-final { scan-assembler {\sldp\td12, d13} }`; `dg-final { scan-assembler {\sldp\td14, d15} }`; `dg-final { scan-assembler-not {\sstp\tq} }`. Code-level signal comes from the presence of `f`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `Clobber all fp/simd regs and verify that the correct ones are saved` | `and restored in the prologue and epilogue of a normal non-SIMD function.`.
