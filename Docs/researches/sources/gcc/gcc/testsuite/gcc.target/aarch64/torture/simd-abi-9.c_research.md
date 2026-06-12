# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/torture/simd-abi-9.c

## Purpose
This file is a torture-style AArch64 regression test for `simd-abi-9`. Its purpose is to keep a previously observed bug, ABI edge case, or optimizer interaction from regressing across optimization levels and backend rewrites.

## Important APIs/Data Structures
Locally defined entry points/helpers: `caller`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `caller`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks.

## Integration Points
It integrates with the shared `check-function-bodies` mechanism, so the inline comment regexes become the contract between the source and GCC’s emitted assembly. Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-options "-fshrink-wrap -ffat-lto-objects"`; `dg-final { scan-assembler {\sstp\tq8, q9} }`; `dg-final { scan-assembler {\sstp\tq10, q11} }`; `dg-final { scan-assembler {\sstp\tq12, q13} }`; `dg-final { scan-assembler {\sstp\tq14, q15} }`; `dg-final { scan-assembler {\sstp\tq16, q17} }`; `dg-final { scan-assembler {\sstp\tq18, q19} }`; `dg-final { scan-assembler {\sstp\tq20, q21} }`; `dg-final { scan-assembler {\sstp\tq22, q23} }`. Code-level signal comes from the presence of `caller`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `caller:	{ target lp64 }` | `	ldr	(w[0-9]+), \[x0\]` | `	cbn?z	\1, [^\n]`.
