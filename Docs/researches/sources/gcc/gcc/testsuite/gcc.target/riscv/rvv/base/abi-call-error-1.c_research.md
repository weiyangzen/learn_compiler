# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-call-error-1.c

## Purpose
This negative compile test ensures GCC rejects passing an RVV typed value to an unprototyped function.

## Important APIs/Data Structures
The file is intentionally minimal: it loads a `vint8m1_t` from memory and calls undeclared `bar(a)`, relying on the diagnostic text to enforce the rule.

## Control Flow
There is a single function, `foo`, which forms a vector value and immediately triggers the forbidden call site. No runtime path exists; the diagnostic is the test.

## Dependencies
It depends on `riscv_vector.h`, RVV-enabled target options, and `-Wno-implicit-function-declaration` so the interesting ABI error is not hidden behind the generic undeclared-function warning path.

## Integration Points
The integration point is semantic checking around old-style/unprototyped calls: GCC must refuse to apply the RVV calling convention when the callee type is unknown.

## Risks
If this check weakens, GCC could emit a call sequence with no valid ABI contract for the vector argument, leading to silent miscompilation rather than a front-end error.

## Test/Build Signals
mode: compile  options: "-march=rv64gcv -mabi=lp64d -Wno-implicit-function-declaration"  expected compile diagnostics: 1 `dg-error` marker(s)
