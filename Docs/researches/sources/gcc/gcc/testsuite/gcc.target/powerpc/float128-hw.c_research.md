# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/float128-hw.c

## Purpose
This file is a GCC testsuite compile-only testcase named `float128-hw.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target lp64` case, and the embedded directives define what counts as success. It covers IEEE 128-bit floating-point support on PowerPC, including ABI, instruction selection, builtins, library interop, and runtime semantics across software and hardware-enabled variants. The visible callable surface is f128_add, f128_sub, f128_mul, f128_div, f128_fma, f128_fms, f128_nfma, f128_nfms, f128_neg, f128_cmove, f128_to_double, f128_to_float, and 10 more. Scenario-shaping compiler options include -mvsx -O2, -mdejagnu-cpu=power9.

## Important APIs/data structures
- Function definitions in the file: f128_add, f128_sub, f128_mul, f128_div, f128_fma, f128_fms, f128_nfma, f128_nfms, f128_neg, f128_cmove, f128_to_double, f128_to_float, f128_to_long, f128_to_ulong, f128_to_int, f128_to_uint, and 6 more.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 22 `return` site(s).
- Final validation is partly deferred to testsuite scans such as \mmfvsrd\M, \mmfvsrwz\M, \mmtvsrd\M, \mmtvsrwa\M, \mxscmpuqp\M, \mxscvdpqp\M, and 17 more, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are f128_add, f128_sub, f128_mul, f128_div, f128_fma, f128_fms, f128_nfma, f128_nfms, f128_neg, f128_cmove, f128_to_double, f128_to_float, and 10 more.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target lp64` with effective-target requirements powerpc_vsx, float128.
- In-source compiler-option dependencies: -mvsx -O2, -mdejagnu-cpu=power9.
- Local macro definitions that shape the testcase: TYPE.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \mmfvsrd\M, \mmfvsrwz\M, \mmtvsrd\M, \mmtvsrwa\M, \mxscmpuqp\M, \mxscvdpqp\M, \mxscvqpdp\M, \mxscvqpdpo\M, and 15 more, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- The float128 family also integrates with PowerPC ABI conventions, libgcc/libm support, and hardware-vs-software target feature gating, so the tests sit across front end, middle end, and backend boundaries.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit \mmfvsrd\M, \mmfvsrwz\M, \mmtvsrd\M, \mmtvsrwa\M, and 19 more while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Float128 behavior is highly configuration-sensitive across software emulation, hardware support, and `long double` mode, so target-gating mistakes can produce false confidence or false failures.

## Test/build signals
- Primary harness mode: `dg-do compile target lp64`.
- In-source build options: -mvsx -O2, -mdejagnu-cpu=power9.
- Effective-target gating: powerpc_vsx, float128.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler {\mmfvsrd\M} } } */, /* { dg-final { scan-assembler {\mmfvsrwz\M} } } */, /* { dg-final { scan-assembler {\mmtvsrd\M} } } */, /* { dg-final { scan-assembler {\mmtvsrwa\M} } } */, /* { dg-final { scan-assembler {\mxscmpuqp\M} } } */, /* { dg-final { scan-assembler {\mxscvdpqp\M} } } */, and 17 more.
