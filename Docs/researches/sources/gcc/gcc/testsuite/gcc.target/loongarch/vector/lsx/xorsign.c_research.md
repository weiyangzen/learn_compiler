# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/xorsign.c

## Purpose
This compile-only file checks that scalar xorsign idioms based on `copysign` compile into LSX logical instructions instead of dedicated floating `copysign` or multiply instructions. It is the scalar analogue of the vectorized `lsx-xorsign.c`.

## Important APIs/Data Structures
The functions `my_xorsign` and `my_xorsignf` return `a * __builtin_copysign(1, b)` for double and float. The test harness requires `vand.v` and `vxor.v` to appear and forbids `fcopysign` and `fmul`.

## Control Flow
Each function consists of a single return statement. The code is intentionally minimal so the backend transformation is easy to expose.

## Dependencies
There are no headers or runtime dependencies. The file is compiled with `-O2 -mlsx`, and validation is entirely through assembler scans.

## Integration Points
This test checks GCC's ability to replace scalar sign-transfer arithmetic with LSX logical operations. It therefore spans builtin semantics, scalar optimization, and target-specific lowering choices.

## Risks
The scan is strategy-specific and may need updates if the backend adopts a different but still valid instruction sequence. The file also does not provide runtime checking on corner cases.

## Test/Build Signals
The file is compile-only. The generated assembly must include `vand.v` and `vxor.v`, and must not include `fcopysign` or `fmul`.
