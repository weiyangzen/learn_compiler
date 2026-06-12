# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/general/match_3.c

## Purpose
This file exercises the semantic ACLE entry points around `svmatch` and verifies that GCC emits the intended SVE2 predicate or vector operation without redundant follow-up instructions. The focus is on middle-end recognition of ACLE idioms and backend selection of the dedicated instruction.

## Important APIs/Data Structures
Headers/helper units: `<arm_sve.h>` Key intrinsic calls: `svmatch`, `svptest_any`, `svptrue_b8`, `svptest_last`, `svptrue_b16` Visible vector/scalar types: `svbool_t`, `svint16_t` Locally defined entry points/helpers: `test1`, `test2`, `test3`, `test4`, `test5`, `test6`

## Control Flow
Control flow is simple and centered on one or more intrinsic wrappers. The test computes a predicate or vector result, optionally feeds it into a secondary query such as `svptest_any`, and then relies on `scan-assembler` directives to prove that GCC kept the idiom in its optimized SVE2 form. Named functions involved in that flow include `test1`, `test2`, `test3`, `test4`, `test5`, `test6`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `<arm_sve.h>`. Because this is an SVE2-focused test, it also depends on the AArch64 backend recognizing SVE/SVE2 ACLE headers, vector modes, and instruction patterns consistently across optimization passes.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-options "-O2"`; `dg-final { scan-assembler-times {\tmatch\t} 6 }`; `dg-final { scan-assembler-times {\tptest\t} 6 }`. Code-level signal comes from the presence of `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `These four are always false, but we don't realize that yet.`.
