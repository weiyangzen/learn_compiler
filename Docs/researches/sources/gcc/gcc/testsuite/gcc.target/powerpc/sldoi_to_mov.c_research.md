# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/sldoi_to_mov.c

## Purpose
Compile-only regression test that validates generated assembly or dump patterns. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
The file exposes little reusable API surface; its practical interface is the test entry point plus the file-local directives and type definitions.

## Control Flow
There is no standalone runtime entry point in this file; most meaningful flow comes from template expansion and backend lowering of the resulting declarations. Post-compilation checks look for dump or assembler signatures such as \mvsldoi\M, so the important outcome is often the exact IR or instruction sequence GCC chooses.

## Dependencies
System/header dependencies: altivec.h. Harness dependencies: modes=compile; options=-O2 -mvsx; requires=powerpc_vsx; final_scans=1.

## Integration Points
It integrates directly with AltiVec/VSX header semantics, so predefined architecture macros and overloaded vector builtins are part of the contract. The broader testsuite sees this file mainly through final scan directives rather than external callers; textual backend output is the integration boundary.

## Risks
The main risk is narrow backend coupling: the file locks in one regression shape, so feature gating or lowering changes may require coordinated test updates.

## Test/Build Signals
Build/test signals come from these directives: modes=compile; options=-O2 -mvsx; requires=powerpc_vsx; final_scans=1. Concrete scan signals include \mvsldoi\M. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

