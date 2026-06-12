# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/prefix-ds-dq.c

## Purpose
If -mstrict-align is enabled by default, we don't get the expected opcodes. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Defined functions: load_uc, load_sc, load_us, load_ss, load_ui, load_si, load_float, load_double, load_float128, store_uc, store_sc, store_us, and 6 more.

## Control Flow
Control flow is organized around helper routine(s) load_uc, load_sc, load_us, load_ss, load_ui, load_si, load_float, load_double, and 10 more; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended. Post-compilation checks look for dump or assembler signatures such as \mextsb\M, \mlbz\M, \mlfd\M, \mlfs\M, \mlha\M, and 10 more, so the important outcome is often the exact IR or instruction sequence GCC chooses.

## Dependencies
Harness dependencies: modes=compile; options=-O2 -mdejagnu-cpu=power10; extra_options=-mno-strict-align; requires=powerpc_prefixed_addr, lp64; final_scans=15.

## Integration Points
The broader testsuite sees this file mainly through final scan directives rather than external callers; textual backend output is the integration boundary.

## Risks
Multiple exact scan assertions make the test brittle to benign instruction-selection churn, scheduling changes, or dump-format edits.

## Test/Build Signals
Build/test signals come from these directives: modes=compile; options=-O2 -mdejagnu-cpu=power10; extra_options=-mno-strict-align; requires=powerpc_prefixed_addr, lp64; final_scans=15. Concrete scan signals include \mextsb\M, \mlbz\M, \mlfd\M, \mlfs\M, \mlha\M, \mlhz\M, and 9 more. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

