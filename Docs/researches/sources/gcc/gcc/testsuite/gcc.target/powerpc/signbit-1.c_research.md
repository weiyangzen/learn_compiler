# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/signbit-1.c

## Purpose
Compile or run test centered on builtin handling, especially __builtin_signbit. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Builtin surface: __builtin_signbit.

## Control Flow
There is no standalone runtime entry point in this file; most meaningful flow comes from template expansion and backend lowering of the resulting declarations.

## Dependencies
Harness dependencies: modes=compile; options=-mdejagnu-cpu=power8 -mvsx -O2 -mfloat128; requires=lp64, ppc_float128_sw, powerpc_vsx; final_scans=6.

## Integration Points
The broader testsuite sees this file mainly through final scan directives rather than external callers; textual backend output is the integration boundary.

## Risks
Multiple exact scan assertions make the test brittle to benign instruction-selection churn, scheduling changes, or dump-format edits.

## Test/Build Signals
Build/test signals come from these directives: modes=compile; options=-mdejagnu-cpu=power8 -mvsx -O2 -mfloat128; requires=lp64, ppc_float128_sw, powerpc_vsx; final_scans=6. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

