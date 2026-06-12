# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/float128-minmax.c

## Purpose
This file is a GCC testsuite compile-only testcase named `float128-minmax.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile` case, and the embedded directives define what counts as success. It covers IEEE 128-bit floating-point support on PowerPC, including ABI, instruction selection, builtins, library interop, and runtime semantics across software and hardware-enabled variants. The visible callable surface is f128_min, f128_max. Scenario-shaping compiler options include -mvsx -O2 -ffast-math, -mdejagnu-cpu=power9.

## Important APIs/data structures
- Function definitions in the file: f128_min, f128_max.
- Target-facing builtin or intrinsic entry points: __builtin_fminf128, __builtin_fmaxf128.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 2 `return` site(s).
- Final validation is partly deferred to testsuite scans such as \mxscmpuqp\M, \mxsmincqp\M, \mxsmaxcqp\M, \mbl\M, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are f128_min, f128_max.

## Dependencies
- DejaGnu action and target gating come from `dg-do none` with effective-target requirements ppc_float128_hw.
- In-source compiler-option dependencies: -mvsx -O2 -ffast-math, -mdejagnu-cpu=power9.
- Local macro definitions that shape the testcase: TYPE.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \mxscmpuqp\M, \mxsmincqp\M, \mxsmaxcqp\M, \mbl\M, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Source calls to __builtin_fminf128, __builtin_fmaxf128 bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.
- The float128 family also integrates with PowerPC ABI conventions, libgcc/libm support, and hardware-vs-software target feature gating, so the tests sit across front end, middle end, and backend boundaries.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit \mxscmpuqp\M, \mxsmincqp\M, \mxsmaxcqp\M, \mbl\M while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Float128 behavior is highly configuration-sensitive across software emulation, hardware support, and `long double` mode, so target-gating mistakes can produce false confidence or false failures.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -mvsx -O2 -ffast-math, -mdejagnu-cpu=power9.
- Effective-target gating: ppc_float128_hw.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times {\mxscmpuqp\M} 2 { target { ! has_arch_pwr10 } } } } */, /* { dg-final { scan-assembler-times {\mxsmincqp\M} 1 { target has_arch_pwr10 } } } */, /* { dg-final { scan-assembler-times {\mxsmaxcqp\M} 1 { target has_arch_pwr10 } } } */, /* { dg-final { scan-assembler-not {\mbl\M} } } */.
