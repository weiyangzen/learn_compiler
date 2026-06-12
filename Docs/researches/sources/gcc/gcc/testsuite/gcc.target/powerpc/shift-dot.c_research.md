# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/shift-dot.c

## Purpose
Check that record-form instructions are used. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Type or vector aliases appear in 2 typedef declaration(s), shaping the exact operand modes under test. Preprocessor controls include M, T1, T2.

## Control Flow
There is no standalone runtime entry point in this file; most meaningful flow comes from template expansion and backend lowering of the resulting declarations. Post-compilation checks look for dump or assembler signatures such as \mrotl[wd]\., \msl[wd]\., \msr[wd]\., \msra[wd]\., \mrotl[wd]i\., and 7 more, so the important outcome is often the exact IR or instruction sequence GCC chooses.

## Dependencies
Harness dependencies: modes=compile; options=-O2; final_scans=12.

## Integration Points
The broader testsuite sees this file mainly through final scan directives rather than external callers; textual backend output is the integration boundary.

## Risks
Some scan expectations are marked with `xfail`, which records known architecture- or endianness-sensitive behavior. Multiple exact scan assertions make the test brittle to benign instruction-selection churn, scheduling changes, or dump-format edits.

## Test/Build Signals
Build/test signals come from these directives: modes=compile; options=-O2; final_scans=12. Concrete scan signals include \mrotl[wd]\., \msl[wd]\., \msr[wd]\., \msra[wd]\., \mrotl[wd]i\., \msl[wd]i\., and 6 more. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

