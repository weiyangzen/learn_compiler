# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/float128-longdouble-math.c

## Purpose
This file is a GCC testsuite compile-only testcase named `float128-longdouble-math.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile` case, and the embedded directives define what counts as success. It covers IEEE 128-bit floating-point support on PowerPC, including ABI, instruction selection, builtins, library interop, and runtime semantics across software and hardware-enabled variants. The visible callable surface is return_ld_arg_ld, return_ld_arg_ld_ld, return_ld_arg_ld_ld_ld, return_ld_arg_cld, return_cld_arg_cld, return_cld_arg_ld, return_cld_arg_cld_cld, return_ld_arg_ld_pi, return_ld_arg_ld_i, return_ld_arg_ld_l, return_ld_arg_i_ld, return_ld_arg_ld_pld, and 4 more. Scenario-shaping compiler options include -mdejagnu-cpu=power9 -O2 -mlong-double-128 -Wno-psabi -mabi=ieeelongdouble.

## Important APIs/data structures
- Function definitions in the file: return_ld_arg_ld, return_ld_arg_ld_ld, return_ld_arg_ld_ld_ld, return_ld_arg_cld, return_cld_arg_cld, return_cld_arg_ld, return_cld_arg_cld_cld, return_ld_arg_ld_pi, return_ld_arg_ld_i, return_ld_arg_ld_l, return_ld_arg_i_ld, return_ld_arg_ld_pld, return_ld_arg_ld_ld_pi, return_i_arg_ld, return_d_arg_d_ld, return_f_arg_f_ld.
- Preprocessor-generated API surface: BUILTIN1, BUILTIN2, BUILTIN3.

## Control flow
- Much of the effective control flow is stamped out by macro expansion so one template can cover many offset, type, or builtin combinations with identical structure.
- Final validation is partly deferred to testsuite scans such as \mbl __acoshieee128, \mbl __acosieee128, \mbl __asinhieee128, \mbl __asinieee128, \mbl __atanhieee128, \mbl __atanieee128, and 84 more, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are return_ld_arg_ld, return_ld_arg_ld_ld, return_ld_arg_ld_ld_ld, return_ld_arg_cld, return_cld_arg_cld, return_cld_arg_ld, return_cld_arg_cld_cld, return_ld_arg_ld_pi, return_ld_arg_ld_i, return_ld_arg_ld_l, return_ld_arg_i_ld, return_ld_arg_ld_pld, and 4 more.

## Dependencies
- DejaGnu action and target gating come from `dg-do none` with effective-target requirements ppc_float128_hw.
- In-source compiler-option dependencies: -mdejagnu-cpu=power9 -O2 -mlong-double-128 -Wno-psabi -mabi=ieeelongdouble.
- Local macro definitions that shape the testcase: BUILTIN1, BUILTIN2, BUILTIN3.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \mbl __acoshieee128, \mbl __acosieee128, \mbl __asinhieee128, \mbl __asinieee128, \mbl __atanhieee128, \mbl __atanieee128, \mbl __cbrtieee128, \mxsrqpi +[0-9]+,[0-9]+,[0-9]+,2, and 82 more, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- The float128 family also integrates with PowerPC ABI conventions, libgcc/libm support, and hardware-vs-software target feature gating, so the tests sit across front end, middle end, and backend boundaries.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit \mbl __acoshieee128, \mbl __acosieee128, \mbl __asinhieee128, \mbl __asinieee128, and 86 more while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Float128 behavior is highly configuration-sensitive across software emulation, hardware support, and `long double` mode, so target-gating mistakes can produce false confidence or false failures.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -mdejagnu-cpu=power9 -O2 -mlong-double-128 -Wno-psabi -mabi=ieeelongdouble.
- Effective-target gating: ppc_float128_hw.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler {\mbl __acoshieee128} } } */, /* { dg-final { scan-assembler {\mbl __acosieee128} } } */, /* { dg-final { scan-assembler {\mbl __asinhieee128} } } */, /* { dg-final { scan-assembler {\mbl __asinieee128} } } */, /* { dg-final { scan-assembler {\mbl __atanhieee128} } } */, /* { dg-final { scan-assembler {\mbl __atanieee128} } } */, and 84 more.
