# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/float128-type-1.c

## Purpose
This file is a GCC testsuite compile-only testcase named `float128-type-1.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target *-*-linux* && lp64` case, and the embedded directives define what counts as success. It covers IEEE 128-bit floating-point support on PowerPC, including ABI, instruction selection, builtins, library interop, and runtime semantics across software and hardware-enabled variants. The visible callable surface is add_scalar, add_complex. Scenario-shaping compiler options include -mdejagnu-cpu=power8 -mvsx -O2 -mno-float128.

## Important APIs/data structures
- Function definitions in the file: add_scalar, add_complex.
- User-defined data structures and aliases: typedefs f128_t, f128c_t.
- Target-facing builtin or intrinsic entry points: __mode__.
- GCC attributes that influence semantics or optimization: __mode__(__TF__), __mode__(__TC__), __mode__(__KF__), __mode__(__KC__).

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 2 `return` site(s).
- Final validation is partly deferred to testsuite scans such as bl __addkf3, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are add_scalar, add_complex.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target *-*-linux* && lp64` with effective-target requirements powerpc_vsx.
- In-source compiler-option dependencies: -mdejagnu-cpu=power8 -mvsx -O2 -mno-float128.
- Attribute parsing or optimization decisions depend on GCC honoring: __mode__(__TF__), __mode__(__TC__), __mode__(__KF__), __mode__(__KC__).

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially bl __addkf3, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Source calls to __mode__ bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.
- GCC attribute or pragma processing participates directly in the contract via __mode__(__TF__), __mode__(__TC__), __mode__(__KF__), __mode__(__KC__).
- The float128 family also integrates with PowerPC ABI conventions, libgcc/libm support, and hardware-vs-software target feature gating, so the tests sit across front end, middle end, and backend boundaries.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit bl __addkf3 while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Float128 behavior is highly configuration-sensitive across software emulation, hardware support, and `long double` mode, so target-gating mistakes can produce false confidence or false failures.

## Test/build signals
- Primary harness mode: `dg-do compile target *-*-linux* && lp64`.
- In-source build options: -mdejagnu-cpu=power8 -mvsx -O2 -mno-float128.
- Effective-target gating: powerpc_vsx.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "bl __addkf3" } } */.
