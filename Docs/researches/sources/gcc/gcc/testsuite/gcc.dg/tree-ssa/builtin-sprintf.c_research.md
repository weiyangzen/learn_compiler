# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf.c

## Purpose
Checks that known `__builtin_sprintf` return values fold to compile-time constants while a runtime fallback still validates real output length and return values. The file header frames it as: Test to verify that the return value of calls to __builtin_sprintf that produce a known number of bytes on output is available for constant folding. With optimization enabled the test will fail to link if any of the assertions fails. Without optimization the test aborts at runtime if any of the assertions fails.

## Important APIs/data structures
Local entry points are checkv, __builtin_vsprintf, __builtin_strlen, __builtin_printf, check, __builtin_va_start, and 28 more. the key builtins under test are __builtin_sprintf, __builtin_va_list, __builtin_vsprintf, __builtin_strlen, __builtin_printf, __builtin_va_start, __builtin_va_end, __builtin_abort. helper macros include LINE, __func__, concat, CAT, TEST_FAILURE, EQL, RNG, IR. the important local data shapes are typedefs size_t.

## Control flow
The file is a runtime harness instead of a pure warning matrix. `EQL` and `RNG` calls drive many small formatter scenarios, `check` and `checkv` compare the builtin return value against `strlen`, and the optimized build path expects impossible failure symbols to be folded away. Observed control-flow markers in the source: 24 `if`, 2 `for`, 3 `while`, and 6 `return`. Because the test is runnable, the source also uses `__builtin_abort`-guarded assertions to verify runtime equivalence in addition to dump checks.

## Dependencies
`dg-do` modes: run { target c99_runtime, link { target { ! c99_runtime skip conditions: not IEEE float layout" { "pdp11-*-* compiler options: -O2 -Wall -Wno-pedantic -fprintf-return-value

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 4 `dg-warning`, 0 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The risk is wrong constant folding for builtin return values or output lengths, which can silently miscompile optimized callers that rely on the return count instead of the bytes in memory. Target gating matters here: architecture width, floating layout, or builtin availability can change the exact dump form or the warning bounds that the test assumes.

## Test/build signals
Modes: run { target c99_runtime, link { target { ! c99_runtime. Options: -O2 -Wall -Wno-pedantic -fprintf-return-value. Inline expectations: 4 warning check(s), 0 bogus-warning check(s), 0 error check(s).
