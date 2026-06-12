# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fp-emulation.h

## Purpose
This header provides software-side helpers that model Intel SSE single-precision corner-case behavior, especially NaN classification and coarse result-state propagation used by floating-point emulation tests.

## Important APIs/data structures
Locally defined routines: `is_snan, is_qnan, intel_sse_math_add, intel_sse_math_sub, intel_sse_math_mul, intel_sse_math_div, state_handler, state_handler_float`. Compiler builtins: `__builtin_isnan`. Notable macros or defines: `FP_EMULATION_H_INCLUDED, INTEL_SSE_MATH_OP`. Included support comes from `<math.h>`. The significant helpers are `is_snan`, `is_qnan`, the `INTEL_SSE_MATH_OP` macro, and the state-propagation routines `state_handler` and `state_handler_float`.

## Control flow
The file defines `is_snan, is_qnan, intel_sse_math_add, intel_sse_math_sub, intel_sse_math_mul, intel_sse_math_div, state_handler, state_handler_float` as a minimal control-flow skeleton. Those routines exist only to make a backend choice visible enough for the DejaGnu scans.

## Dependencies
Source-level dependencies: `<math.h>`. Externally provided symbols or callbacks: `__builtin_isnan, INTEL_SSE_MATH_OP`. Compiler-provided operations under test: `__builtin_isnan`. It also assumes the includer has already provided `union32f_ud`, because this header uses that union without defining it locally.

## Integration points
The primary integration point is DejaGnu: directives select the target, compiler flags, and final pattern checks that connect this source file to GCC’s regression suite.

## Risks
This header intentionally approximates FP behavior with helper logic and symbolic state codes, so the risk is semantic skew from real hardware behavior, especially around signaling NaNs, infinities, and mixed exceptional cases. The undeclared `union32f_ud` dependency is another maintenance hazard.

## Test/build signals
The file relies on its surrounding test harness rather than local scan directives.
