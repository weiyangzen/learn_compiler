# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/rs6000-fpint.c

## Purpose
Target-specific regression test for GCC PowerPC code generation.

## Important APIs/Data Structures
Defined functions: style.

## Control Flow
Control flow is organized around helper routine(s) style; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended.

## Dependencies
Harness dependencies: options=-mno-powerpc-gfxopt -mdejagnu-cpu=power6; final_scans=1.

## Integration Points
The broader testsuite sees this file mainly through final scan directives rather than external callers; textual backend output is the integration boundary.

## Risks
The main risk is narrow backend coupling: the file locks in one regression shape, so feature gating or lowering changes may require coordinated test updates.

## Test/Build Signals
Build/test signals come from these directives: options=-mno-powerpc-gfxopt -mdejagnu-cpu=power6; final_scans=1. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

