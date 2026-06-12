# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/float128-complex-2.c

## Purpose
This file is a GCC testsuite compile-only testcase named `float128-complex-2.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target powerpc*-*-linux*` case, and the embedded directives define what counts as success. It covers IEEE 128-bit floating-point support on PowerPC, including ABI, instruction selection, builtins, library interop, and runtime semantics across software and hardware-enabled variants. The visible callable surface is cfloat1, cfloat2, cdouble1, cdouble2, cfloat128_1, cfloat128_2, cldouble1, cldouble2. Scenario-shaping compiler options include -O2 -mvsx -mfloat128-hardware, -mdejagnu-cpu=power9.

## Important APIs/data structures
- Callable declarations or prototypes visible in source: cfloat1, cfloat2, cdouble1, cdouble2, cfloat128_1, cfloat128_2, cldouble1, cldouble2.
- External symbols referenced or redeclared: cfloat1, cfloat2, cdouble1, cdouble2, cfloat128_1, cfloat128_2, cldouble1, cldouble2.
- User-defined data structures and aliases: typedefs float_complex, double_complex, float128_complex, ldouble_complex.
- Preprocessor-generated API surface: FLOAT_ARG(add, +), FLOAT_ARG(sub, -), FLOAT_ARG(mul, *), FLOAT_ARG(div, /), FLOAT_PTR(add, +), FLOAT_PTR(sub, -), FLOAT_PTR(mul, *), FLOAT_PTR(div, /), FLOAT_CALL(), DOUBLE_ARG(add, +), and 26 more.
- GCC attributes that influence semantics or optimization: mode(KC), mode(TC).

## Control flow
- Much of the effective control flow is stamped out by macro expansion so one template can cover many offset, type, or builtin combinations with identical structure.
- Observable flow-shaping constructs in the raw source include 2 `return` site(s).
- Final validation is partly deferred to testsuite scans such as xsaddqp, xssubqp, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are cfloat1, cfloat2, cdouble1, cdouble2, cfloat128_1, cfloat128_2, cldouble1, cldouble2.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target powerpc*-*-linux*` with effective-target requirements powerpc_float128_hw_ok.
- In-source compiler-option dependencies: -O2 -mvsx -mfloat128-hardware, -mdejagnu-cpu=power9.
- Local macro definitions that shape the testcase: FLOAT_ARG, FLOAT_PTR, FLOAT_CALL, DOUBLE_ARG, DOUBLE_PTR, DOUBLE_CALL, FLOAT128_ARG, FLOAT128_PTR, FLOAT128_CALL, LDOUBLE_ARG, LDOUBLE_PTR, LDOUBLE_CALL, ARG_OP, PTR_OP, and 1 more.
- Attribute parsing or optimization decisions depend on GCC honoring: mode(KC), mode(TC).

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially xsaddqp, xssubqp, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- GCC attribute or pragma processing participates directly in the contract via mode(KC), mode(TC).
- The float128 family also integrates with PowerPC ABI conventions, libgcc/libm support, and hardware-vs-software target feature gating, so the tests sit across front end, middle end, and backend boundaries.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit xsaddqp, xssubqp while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Float128 behavior is highly configuration-sensitive across software emulation, hardware support, and `long double` mode, so target-gating mistakes can produce false confidence or false failures.

## Test/build signals
- Primary harness mode: `dg-do compile target powerpc*-*-linux*`.
- In-source build options: -O2 -mvsx -mfloat128-hardware, -mdejagnu-cpu=power9.
- Effective-target gating: powerpc_float128_hw_ok.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "xsaddqp" } } */, /* { dg-final { scan-assembler "xssubqp" } } */.
