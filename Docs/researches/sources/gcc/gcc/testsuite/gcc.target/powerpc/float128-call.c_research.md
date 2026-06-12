# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/float128-call.c

## Purpose
This file is a GCC testsuite compile-only testcase named `float128-call.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target powerpc*-*-linux*` case, and the embedded directives define what counts as success. It covers IEEE 128-bit floating-point support on PowerPC, including ABI, instruction selection, builtins, library interop, and runtime semantics across software and hardware-enabled variants. The visible callable surface is one, store. Scenario-shaping compiler options include -O2 -mdejagnu-cpu=power7 -mfloat128 -mno-regnames.

## Important APIs/data structures
- Function definitions in the file: one, store.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 1 `return` site(s).
- Final validation is partly deferred to testsuite scans such as \mlxvd2x 34\M|\mlvx 2\M|\mp?lxvx? 34\M, \mstxvd2x 34\M|\mstvx 2\M|\mp?stxvx? 34\M, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are one, store.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target powerpc*-*-linux*` with effective-target requirements powerpc_float128_sw_ok.
- In-source compiler-option dependencies: -O2 -mdejagnu-cpu=power7 -mfloat128 -mno-regnames.
- Local macro definitions that shape the testcase: TYPE, TEN.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \mlxvd2x 34\M|\mlvx 2\M|\mp?lxvx? 34\M, \mstxvd2x 34\M|\mstvx 2\M|\mp?stxvx? 34\M, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- The float128 family also integrates with PowerPC ABI conventions, libgcc/libm support, and hardware-vs-software target feature gating, so the tests sit across front end, middle end, and backend boundaries.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit \mlxvd2x 34\M|\mlvx 2\M|\mp?lxvx? 34\M, \mstxvd2x 34\M|\mstvx 2\M|\mp?stxvx? 34\M while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Float128 behavior is highly configuration-sensitive across software emulation, hardware support, and `long double` mode, so target-gating mistakes can produce false confidence or false failures.

## Test/build signals
- Primary harness mode: `dg-do compile target powerpc*-*-linux*`.
- In-source build options: -O2 -mdejagnu-cpu=power7 -mfloat128 -mno-regnames.
- Effective-target gating: powerpc_float128_sw_ok.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler {\mlxvd2x 34\M|\mlvx 2\M|\mp?lxvx? 34\M} } } */, /* { dg-final { scan-assembler {\mstxvd2x 34\M|\mstvx 2\M|\mp?stxvx? 34\M} } } */.
