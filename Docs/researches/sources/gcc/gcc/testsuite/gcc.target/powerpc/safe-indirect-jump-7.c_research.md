# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/safe-indirect-jump-7.c

## Purpose
Target-specific regression test for GCC PowerPC code generation. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Defined functions: bar.

## Control Flow
Control flow is organized around helper routine(s) bar; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended.

## Dependencies
Harness dependencies: modes=compile; extra_options=-mno-speculate-indirect-jumps; final_scans=2; expected_warnings='-mno-speculate-indirect-jumps' is deprecated.

## Integration Points
The broader testsuite sees this file mainly through final scan directives rather than external callers; textual backend output is the integration boundary.

## Risks
Diagnostics are part of the expected contract, so frontend wording or option-gating changes can break the test even when code generation is stable.

## Test/Build Signals
Build/test signals come from these directives: modes=compile; extra_options=-mno-speculate-indirect-jumps; final_scans=2; expected_warnings='-mno-speculate-indirect-jumps' is deprecated. Passing means GCC emits the expected diagnostics and does not ICE while doing so.

