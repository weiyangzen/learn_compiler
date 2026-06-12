# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/prefix-stack-protect.c

## Purpose
Compile-only regression test that validates generated assembly or dump patterns. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Defined functions: bar.

## Control Flow
Control flow is organized around helper routine(s) bar; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended. Post-compilation checks look for dump or assembler signatures such as \mpld\M, \mpstd\M, so the important outcome is often the exact IR or instruction sequence GCC chooses.

## Dependencies
Harness dependencies: modes=compile; options=-O2 -mdejagnu-cpu=power10 -fstack-protector-strong; requires=powerpc_prefixed_addr, lp64; final_scans=2.

## Integration Points
The broader testsuite sees this file mainly through final scan directives rather than external callers; textual backend output is the integration boundary.

## Risks
The main risk is narrow backend coupling: the file locks in one regression shape, so feature gating or lowering changes may require coordinated test updates.

## Test/Build Signals
Build/test signals come from these directives: modes=compile; options=-O2 -mdejagnu-cpu=power10 -fstack-protector-strong; requires=powerpc_prefixed_addr, lp64; final_scans=2. Concrete scan signals include \mpld\M, \mpstd\M. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

