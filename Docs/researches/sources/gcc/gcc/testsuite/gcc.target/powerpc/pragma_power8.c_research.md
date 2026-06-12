# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/pragma_power8.c

## Purpose
Ensure there is no explicit -mno-vsx etc., otherwise the below bif __builtin_vec_vcmpeq_p replies on power8 vsx would fail. This file checks frontend target-option state transitions rather than a large runtime algorithm. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Defined functions: test1, test2, test3, test3b. Builtin surface: __builtin_vec_vcmpeq_p. Type or vector aliases appear in 1 typedef declaration(s), shaping the exact operand modes under test.

## Control Flow
Control flow is organized around helper routine(s) test1, test2, test3, test3b; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended. `#pragma GCC` directives alter target state in sequence (target ("cpu=power6,altivec"), target ("cpu=power7"), target ("cpu=power8")), so later declarations intentionally compile under a different architectural environment than earlier ones.

## Dependencies
System/header dependencies: altivec.h, altivec.h, altivec.h. Harness dependencies: modes=compile; options=-mdejagnu-cpu=power6 -maltivec -O2; requires=lp64, powerpc_vsx.

## Integration Points
It integrates directly with AltiVec/VSX header semantics, so predefined architecture macros and overloaded vector builtins are part of the contract. Target pragmas make integration order-sensitive: includes or declarations before the pragma establish one feature set, and later sections intentionally override it.

## Risks
The main risk is narrow backend coupling: the file locks in one regression shape, so feature gating or lowering changes may require coordinated test updates.

## Test/Build Signals
Build/test signals come from these directives: modes=compile; options=-mdejagnu-cpu=power6 -maltivec -O2; requires=lp64, powerpc_vsx. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

