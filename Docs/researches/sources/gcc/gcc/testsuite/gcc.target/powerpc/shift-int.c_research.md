# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/shift-int.c

## Purpose
Check that shifts do not get unnecessary extends. See PR66706 for a case where this failed. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Type or vector aliases appear in 2 typedef declaration(s), shaping the exact operand modes under test.

## Control Flow
There is no standalone runtime entry point in this file; most meaningful flow comes from template expansion and backend lowering of the resulting declarations. Post-compilation checks look for dump or assembler signatures such as (?n)^\s+[a-z], (?n)^\s+blr, so the important outcome is often the exact IR or instruction sequence GCC chooses.

## Dependencies
Harness dependencies: modes=compile; options=-O2; final_scans=2.

## Integration Points
The broader testsuite sees this file mainly through final scan directives rather than external callers; textual backend output is the integration boundary.

## Risks
The main risk is narrow backend coupling: the file locks in one regression shape, so feature gating or lowering changes may require coordinated test updates.

## Test/Build Signals
Build/test signals come from these directives: modes=compile; options=-O2; final_scans=2. Concrete scan signals include (?n)^\s+[a-z], (?n)^\s+blr. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

