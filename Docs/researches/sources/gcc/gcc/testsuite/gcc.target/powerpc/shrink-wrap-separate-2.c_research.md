# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/shrink-wrap-separate-2.c

## Purpose
Compile or run test centered on builtin handling, especially __builtin_expect. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Defined functions: f. Builtin surface: __builtin_expect. File-scope state includes a.

## Control Flow
Control flow is organized around helper routine(s) f; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended. The file contains 1 explicit loop construct(s), which signals repeated data-path processing such as vector walks, reciprocal checks, or exhaustive pattern instantiation. Post-compilation checks look for dump or assembler signatures such as \mmflr\M.*\mbl\M.*\mmflr\M.*\mbl\M, so the important outcome is often the exact IR or instruction sequence GCC chooses.

## Dependencies
Harness dependencies: modes=compile { target powerpc*-*-*; options=-O2; final_scans=1.

## Integration Points
The broader testsuite sees this file mainly through final scan directives rather than external callers; textual backend output is the integration boundary.

## Risks
The main risk is narrow backend coupling: the file locks in one regression shape, so feature gating or lowering changes may require coordinated test updates.

## Test/Build Signals
Build/test signals come from these directives: modes=compile { target powerpc*-*-*; options=-O2; final_scans=1. Concrete scan signals include \mmflr\M.*\mbl\M.*\mmflr\M.*\mbl\M. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

