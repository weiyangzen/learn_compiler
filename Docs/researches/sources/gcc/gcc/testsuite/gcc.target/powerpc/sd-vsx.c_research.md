# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/sd-vsx.c

## Purpose
Target-specific regression test for GCC PowerPC code generation. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Defined functions: inc_dec32. File-scope state includes a.

## Control Flow
Control flow is organized around helper routine(s) inc_dec32; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended.

## Dependencies
Harness dependencies: modes=compile { target { powerpc*-*-*; options=-O2 -mdejagnu-cpu=power7 -mhard-dfp; requires=powerpc_vsx, dfp; final_scans=7.

## Integration Points
The broader testsuite sees this file mainly through final scan directives rather than external callers; textual backend output is the integration boundary.

## Risks
Multiple exact scan assertions make the test brittle to benign instruction-selection churn, scheduling changes, or dump-format edits.

## Test/Build Signals
Build/test signals come from these directives: modes=compile { target { powerpc*-*-*; options=-O2 -mdejagnu-cpu=power7 -mhard-dfp; requires=powerpc_vsx, dfp; final_scans=7. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

