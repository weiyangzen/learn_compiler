# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/float128-3.c

## Purpose
This file is a GCC testsuite compile-only testcase named `float128-3.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target powerpc*-*-linux*` case, and the embedded directives define what counts as success. It covers IEEE 128-bit floating-point support on PowerPC, including ABI, instruction selection, builtins, library interop, and runtime semantics across software and hardware-enabled variants. The visible callable surface is qadd. Scenario-shaping compiler options include -O2 -mvsx -mno-float128.

## Important APIs/data structures
- Function definitions in the file: qadd.
- GCC pragma controls visible in source: GCC target("float128").

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 1 `return` site(s).
- Named function entry points participating directly in this flow are qadd.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target powerpc*-*-linux*` with effective-target requirements powerpc_vsx.
- In-source compiler-option dependencies: -O2 -mvsx -mno-float128.
- Pragma-handling dependencies: GCC target("float128").

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- GCC attribute or pragma processing participates directly in the contract via GCC target("float128").
- The float128 family also integrates with PowerPC ABI conventions, libgcc/libm support, and hardware-vs-software target feature gating, so the tests sit across front end, middle end, and backend boundaries.

## Risks
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Float128 behavior is highly configuration-sensitive across software emulation, hardware support, and `long double` mode, so target-gating mistakes can produce false confidence or false failures.

## Test/build signals
- Primary harness mode: `dg-do compile target powerpc*-*-linux*`.
- In-source build options: -O2 -mvsx -mno-float128.
- Effective-target gating: powerpc_vsx.
- The main success signal is successful compilation, assembly, linking, or execution under the requested target/options, with little extra post-processing in the harness.
