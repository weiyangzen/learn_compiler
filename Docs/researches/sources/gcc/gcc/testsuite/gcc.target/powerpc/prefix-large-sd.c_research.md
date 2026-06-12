# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/prefix-large-sd.c

## Purpose
Compile-only regression test that validates generated assembly or dump patterns. This file is one typed instantiation of the shared large-offset prefixed-address template. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Preprocessor controls include TYPE.

## Control Flow
There is no standalone runtime entry point in this file; most meaningful flow comes from template expansion and backend lowering of the resulting declarations. Post-compilation checks look for dump or assembler signatures such as \mpli\M, \mlfiwzx\M, \mstfiwx\M, so the important outcome is often the exact IR or instruction sequence GCC chooses.

## Dependencies
Listed-source dependencies: sources/gcc/gcc/testsuite/gcc.target/powerpc/prefix-large.h. Harness dependencies: modes=compile; options=-O2 -mdejagnu-cpu=power10; requires=powerpc_prefixed_addr, dfp; final_scans=3.

## Integration Points
Its main integration point is composition with sources/gcc/gcc/testsuite/gcc.target/powerpc/prefix-large.h. The broader testsuite sees this file mainly through final scan directives rather than external callers; textual backend output is the integration boundary.

## Risks
The main risk is narrow backend coupling: the file locks in one regression shape, so feature gating or lowering changes may require coordinated test updates.

## Test/Build Signals
Build/test signals come from these directives: modes=compile; options=-O2 -mdejagnu-cpu=power10; requires=powerpc_prefixed_addr, dfp; final_scans=3. Concrete scan signals include \mpli\M, \mlfiwzx\M, \mstfiwx\M. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

