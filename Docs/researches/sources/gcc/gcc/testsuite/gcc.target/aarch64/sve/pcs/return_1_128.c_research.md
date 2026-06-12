# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/return_1_128.c

## Purpose
This compile-only test validates returning `__SVBool_t` predicates and consuming them immediately with `svcntp_b8` under a fixed 128-bit SVE configuration that collapses many operations to q-register traffic. It ensures the predicate result lives in the expected p-register form all the way across the call boundary.

## Important APIs/data structures
local functions: __attribute__; ACLE entry points: svcntp_b8; attributes/macros affecting ABI: noipa.

## Control flow
A simple `callee_pred` loads a predicate from memory and returns it. The companion caller invokes that callee and immediately feeds the returned predicate into `svcntp_b8`. The body comments assert that the returned value stays in `p0` and that no extra marshalling code appears.

## Dependencies
headers: <arm_sve.h>; attributes: noipa; SVE ACLE intrinsics: svcntp_b8; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; function-body regexes are the primary oracle for prologue/epilogue or call-lowering shape.

## Risks
Predicate results are easy to mishandle because they live in the p-register bank rather than the scalar or z-register bank. A regression would break both direct callers and any optimizer pass that assumes the result is already in the right predicate register.

## Test/build signals
`dg-do`: compile; `dg-options`: -O -msve-vector-bits=128 -g; `dg-final` blocks: 1; `check-function-bodies`: 1; `scan-assembler*`: 0; `dg-error`: 0.
