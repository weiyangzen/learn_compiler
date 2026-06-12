# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/safe-indirect-jump-3.c

## Purpose
Compile-only regression test that validates generated assembly or dump patterns. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Defined functions: foo.

## Control Flow
Control flow is organized around helper routine(s) foo; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended. Post-compilation checks look for dump or assembler signatures such as b \$, so the important outcome is often the exact IR or instruction sequence GCC chooses.

## Dependencies
Harness dependencies: modes=compile; options=-fjump-tables -mno-speculate-indirect-jumps; final_scans=3; expected_warnings='-mno-speculate-indirect-jumps' is deprecated.

## Integration Points
The broader testsuite sees this file mainly through final scan directives rather than external callers; textual backend output is the integration boundary.

## Risks
Diagnostics are part of the expected contract, so frontend wording or option-gating changes can break the test even when code generation is stable.

## Test/Build Signals
Build/test signals come from these directives: modes=compile; options=-fjump-tables -mno-speculate-indirect-jumps; final_scans=3; expected_warnings='-mno-speculate-indirect-jumps' is deprecated. Concrete scan signals include b \$. Passing means GCC emits the expected diagnostics and does not ICE while doing so.

