# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/pure-builtin-redundant-load.c

## Purpose
Compile-only regression test that validates generated assembly or dump patterns. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Defined functions: foo, biz, bar. File-scope state includes load_data.

## Control Flow
Control flow is organized around helper routine(s) foo, biz, bar; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended. Post-compilation checks look for dump or assembler signatures such as Removing dead stmt r13_. = load_data;, Removing dead stmt r23_. = load_data;, Removing dead stmt r33_. = load_data;, so the important outcome is often the exact IR or instruction sequence GCC chooses.

## Dependencies
System/header dependencies: altivec.h. Harness dependencies: modes=compile; options=-O2 -fdump-tree-fre-all -mvsx; requires=powerpc_vsx; final_scans=3.

## Integration Points
It integrates directly with AltiVec/VSX header semantics, so predefined architecture macros and overloaded vector builtins are part of the contract. The broader testsuite sees this file mainly through final scan directives rather than external callers; textual backend output is the integration boundary.

## Risks
The main risk is narrow backend coupling: the file locks in one regression shape, so feature gating or lowering changes may require coordinated test updates.

## Test/Build Signals
Build/test signals come from these directives: modes=compile; options=-O2 -fdump-tree-fre-all -mvsx; requires=powerpc_vsx; final_scans=3. Concrete scan signals include Removing dead stmt r13_. = load_data;, Removing dead stmt r23_. = load_data;, Removing dead stmt r33_. = load_data;. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

