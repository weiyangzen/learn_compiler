# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/pragma_misc9.c

## Purpose
Target-specific regression test for GCC PowerPC code generation. This file checks frontend target-option state transitions rather than a large runtime algorithm. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Defined functions: test1, test2, test3, test4, test5.

## Control Flow
Control flow is organized around helper routine(s) test1, test2, test3, test4, test5; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended. `#pragma GCC` directives alter target state in sequence (target ("cpu=power8"), target ("cpu=power7"), target ("cpu=power6")), so later declarations intentionally compile under a different architectural environment than earlier ones.

## Dependencies
System/header dependencies: altivec.h. Harness dependencies: modes=compile; options=-mdejagnu-cpu=power9 -maltivec -O2; requires=powerpc_vsx, lp64; expected_errors='__builtin_altivec_vcmpnezw' requires the '-mcpu=power9' and '-mvsx' options, '__builtin_altivec_vmrgew_v4si' requires the '-mcpu=power8' and '-mvsx' options, '__builtin_vsx_xxsldwi_4si' requires the '-mvsx' option.

## Integration Points
It integrates directly with AltiVec/VSX header semantics, so predefined architecture macros and overloaded vector builtins are part of the contract. Target pragmas make integration order-sensitive: includes or declarations before the pragma establish one feature set, and later sections intentionally override it.

## Risks
Diagnostics are part of the expected contract, so frontend wording or option-gating changes can break the test even when code generation is stable.

## Test/Build Signals
Build/test signals come from these directives: modes=compile; options=-mdejagnu-cpu=power9 -maltivec -O2; requires=powerpc_vsx, lp64; expected_errors='__builtin_altivec_vcmpnezw' requires the '-mcpu=power9' and '-mvsx' options, '__builtin_altivec_vmrgew_v4si' requires the '-mcpu=power8' and '-mvsx' options, '__builtin_vsx_xxsldwi_4si' requires the '-mvsx' option. Passing means GCC emits the expected diagnostics and does not ICE while doing so.

