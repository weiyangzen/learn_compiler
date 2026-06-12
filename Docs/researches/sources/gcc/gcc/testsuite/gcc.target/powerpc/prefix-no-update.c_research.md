# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/prefix-no-update.c

## Purpose
Compile-only regression test that validates generated assembly or dump patterns. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Defined functions: inc_load, dec_load, inc_store, dec_store. Preprocessor controls include SIZE.

## Control Flow
Control flow is organized around helper routine(s) inc_load, dec_load, inc_store, dec_store; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended. Post-compilation checks look for dump or assembler signatures such as \mlwz\M, \mstw\M, \mpaddi\M, \mplwz\M, \mpstw\M, and 4 more, so the important outcome is often the exact IR or instruction sequence GCC chooses.

## Dependencies
Harness dependencies: modes=compile; options=-O2 -mdejagnu-cpu=power10; requires=powerpc_prefixed_addr, lp64; final_scans=9.

## Integration Points
The broader testsuite sees this file mainly through final scan directives rather than external callers; textual backend output is the integration boundary.

## Risks
Multiple exact scan assertions make the test brittle to benign instruction-selection churn, scheduling changes, or dump-format edits.

## Test/Build Signals
Build/test signals come from these directives: modes=compile; options=-O2 -mdejagnu-cpu=power10; requires=powerpc_prefixed_addr, lp64; final_scans=9. Concrete scan signals include \mlwz\M, \mstw\M, \mpaddi\M, \mplwz\M, \mpstw\M, \mplwzu\M, and 3 more. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

