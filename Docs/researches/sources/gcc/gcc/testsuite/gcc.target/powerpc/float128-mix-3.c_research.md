# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/float128-mix-3.c

## Purpose
This file is a GCC testsuite diagnostic testcase named `float128-mix-3.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile` case, and the embedded directives define what counts as success. It covers IEEE 128-bit floating-point support on PowerPC, including ABI, instruction selection, builtins, library interop, and runtime semantics across software and hardware-enabled variants. The visible callable surface is add, sub. Scenario-shaping compiler options include -O2 -mvsx -Wno-psabi -mabi=ibmlongdouble -mlong-double-128.

## Important APIs/data structures
- Function definitions in the file: add, sub.

## Control flow
- Control flow is intentionally trivial because the real behavior under test is option parsing or semantic rejection before interesting code generation happens.
- Observable flow-shaping constructs in the raw source include 2 `return` site(s).
- Named function entry points participating directly in this flow are add, sub.

## Dependencies
- DejaGnu action and target gating come from `dg-do none` with effective-target requirements ppc_float128_sw.
- In-source compiler-option dependencies: -O2 -mvsx -Wno-psabi -mabi=ibmlongdouble -mlong-double-128.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- The float128 family also integrates with PowerPC ABI conventions, libgcc/libm support, and hardware-vs-software target feature gating, so the tests sit across front end, middle end, and backend boundaries.

## Risks
- Diagnostic matching is string-sensitive, so wording or option-parser refactors can break the test even when rejection behavior is still materially correct.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Float128 behavior is highly configuration-sensitive across software emulation, hardware support, and `long double` mode, so target-gating mistakes can produce false confidence or false failures.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -mvsx -Wno-psabi -mabi=ibmlongdouble -mlong-double-128.
- Effective-target gating: ppc_float128_sw.
- Expected diagnostic markers embedded in the source: return a+b; /* { dg-error "IEEE 128-bit and IBM 128-bit floating point" } */, return a-b; /* { dg-error "IEEE 128-bit and IBM 128-bit floating point" } */.
