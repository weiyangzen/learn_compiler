# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/maxnmv_f64.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for 64-bit floating-point numeric maximum reduction. It checks that both the typed intrinsic and the overloaded alias collapse to a single scalar-producing `fmaxnmv` instruction.

## Important APIs/Data Structures
Primary APIs are `svmaxnmv_f64` and overloaded `svmaxnmv` with `TEST_REDUCTION_D` as the harness macro. The input vector type is `svfloat64_t`, the reduced scalar result is `double/float64_t`, and predicate register `p0` determines which lanes participate.

## Control Flow
The control flow is intentionally minimal: one macro-generated function reduces `z0` directly into the return scalar and a second reduces an alternate vector source. That tied-versus-untied split verifies that GCC does not introduce unnecessary moves around the scalar destination.

## Dependencies
The only explicit source dependency is `#include "test_sve_acle.h"`, which supplies the ACLE declarations, the `TEST_*` macro harnesses, and the supporting typedefs used by the test cases. The file also depends on DejaGnu/GCC testsuite plumbing through the leading `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }` directive, which turns the adjacent comment regexes into assembly assertions after compilation.

## Integration Points
This file sits at the junction of ACLE reduction semantics, scalar result typing, and AArch64 backend lowering for `fmaxnmv`. The regex comments are the contract ensuring the frontend call graph ends as one reduction instruction plus `ret`.

## Risks
The main risk is reduction lowering drifting toward extra moves or the wrong reduction opcode, especially if backend canonicalization confuses `fmaxnmv` with a nearby non-numeric or ordinary min/max form. Because the file is short, any added setup instruction would usually signal a real regression in register or predicate handling.

## Test/Build Signals
The pass/fail signal is the `check-function-bodies` matcher. This file contains 2 named reduction case(s) and expects instructions such as `fmaxnmv, ret`.
