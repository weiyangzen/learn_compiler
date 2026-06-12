# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/shrink-wrap-separate-1.c

## Purpose
Compile-only regression test that validates generated assembly or dump patterns. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Defined functions: f.

## Control Flow
Control flow is organized around helper routine(s) f; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended. Post-compilation checks look for dump or assembler signatures such as \mmflr\M.*\mbl\M.*\mmflr\M.*\mbl\M, so the important outcome is often the exact IR or instruction sequence GCC chooses.

## Dependencies
Harness dependencies: modes=compile { target powerpc*-*-*; options=-O2; final_scans=1.

## Integration Points
The broader testsuite sees this file mainly through final scan directives rather than external callers; textual backend output is the integration boundary.

## Risks
The main risk is narrow backend coupling: the file locks in one regression shape, so feature gating or lowering changes may require coordinated test updates.

## Test/Build Signals
Build/test signals come from these directives: modes=compile { target powerpc*-*-*; options=-O2; final_scans=1. Concrete scan signals include \mmflr\M.*\mbl\M.*\mmflr\M.*\mbl\M. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

