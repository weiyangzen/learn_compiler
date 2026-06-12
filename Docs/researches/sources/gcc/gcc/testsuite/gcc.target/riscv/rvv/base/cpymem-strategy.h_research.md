# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/cpymem-strategy.h

## Purpose
This file is part of the stringop-strategy coverage for RVV-enabled `memcpy` expansion. It pairs a specific `-mstringop-strategy` option with a shared helper so the testsuite can verify whether GCC chooses vector code or a libc call under that policy.

## Important APIs/data structures
Key vector/data types: `a`, `b`. Defined functions: `f1`, `f2`.

## Control flow
The file defines 2 top-level function(s): `f1`, `f2`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies


## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. These files also touch GCC middle-end builtin expansion for string operations, so changes in generic builtin lowering can break them even when RVV instruction patterns stay unchanged.

## Risks
These tests are sensitive to heuristics such as length thresholds, LMUL selection, alignment assumptions, and libcall-vs-inline policy, so backend or middle-end tuning can change the expected sequence. Because this file is a helper header, small changes can fan out into multiple tests that assume its exact helper semantics or clobber list.

## Test/build signals
The file relies on the default testsuite compile path with no extra signal beyond successful processing.
