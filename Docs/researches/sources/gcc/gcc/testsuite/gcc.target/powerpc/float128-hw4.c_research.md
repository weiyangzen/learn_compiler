# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/float128-hw4.c

## Purpose
This file is a GCC testsuite compile-only testcase named `float128-hw4.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target lp64` case, and the embedded directives define what counts as success. It covers IEEE 128-bit floating-point support on PowerPC, including ABI, instruction selection, builtins, library interop, and runtime semantics across software and hardware-enabled variants. The visible callable surface is get_double_exponent, get_float128_exponent, get_double_mantissa, get_float128_mantissa, set_double_exponent_ulong, set_float128_exponent_uint128, set_double_exponent_double, set_float128_exponent_float128, sqrt_odd, trunc_odd, add_odd, sub_odd, and 6 more. Scenario-shaping compiler options include -mvsx -O2 -mabi=ieeelongdouble -Wno-psabi, -mdejagnu-cpu=power9.

## Important APIs/data structures
- Function definitions in the file: get_double_exponent, get_float128_exponent, get_double_mantissa, get_float128_mantissa, set_double_exponent_ulong, set_float128_exponent_uint128, set_double_exponent_double, set_float128_exponent_float128, sqrt_odd, trunc_odd, add_odd, sub_odd, mul_odd, div_odd, fma_odd, fms_odd, and 2 more.
- Target-facing builtin or intrinsic entry points: __builtin_vec_scalar_extract_exp, __builtin_vec_scalar_extract_sig, __builtin_vec_scalar_insert_exp, __builtin_sqrtf128_round_to_odd, __builtin_truncf128_round_to_odd, __builtin_addf128_round_to_odd, __builtin_subf128_round_to_odd, __builtin_mulf128_round_to_odd, __builtin_divf128_round_to_odd, __builtin_fmaf128_round_to_odd.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 18 `return` site(s).
- Final validation is partly deferred to testsuite scans such as \mxsiexpdp\M, \mxsiexpqp\M, \mxsxexpdp\M, \mxsxexpqp\M, \mxsxsigdp\M, \mxsxsigqp\M, and 10 more, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are get_double_exponent, get_float128_exponent, get_double_mantissa, get_float128_mantissa, set_double_exponent_ulong, set_float128_exponent_uint128, set_double_exponent_double, set_float128_exponent_float128, sqrt_odd, trunc_odd, add_odd, sub_odd, and 6 more.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target lp64` with effective-target requirements powerpc_vsx, float128.
- In-source compiler-option dependencies: -mvsx -O2 -mabi=ieeelongdouble -Wno-psabi, -mdejagnu-cpu=power9.
- Local macro definitions that shape the testcase: TYPE.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \mxsiexpdp\M, \mxsiexpqp\M, \mxsxexpdp\M, \mxsxexpqp\M, \mxsxsigdp\M, \mxsxsigqp\M, \mxsaddqpo\M, \mxsdivqpo\M, and 8 more, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Source calls to __builtin_vec_scalar_extract_exp, __builtin_vec_scalar_extract_sig, __builtin_vec_scalar_insert_exp, __builtin_sqrtf128_round_to_odd, __builtin_truncf128_round_to_odd, __builtin_addf128_round_to_odd, __builtin_subf128_round_to_odd, __builtin_mulf128_round_to_odd, __builtin_divf128_round_to_odd, __builtin_fmaf128_round_to_odd bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.
- The float128 family also integrates with PowerPC ABI conventions, libgcc/libm support, and hardware-vs-software target feature gating, so the tests sit across front end, middle end, and backend boundaries.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit \mxsiexpdp\M, \mxsiexpqp\M, \mxsxexpdp\M, \mxsxexpqp\M, and 12 more while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Float128 behavior is highly configuration-sensitive across software emulation, hardware support, and `long double` mode, so target-gating mistakes can produce false confidence or false failures.

## Test/build signals
- Primary harness mode: `dg-do compile target lp64`.
- In-source build options: -mvsx -O2 -mabi=ieeelongdouble -Wno-psabi, -mdejagnu-cpu=power9.
- Effective-target gating: powerpc_vsx, float128.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler {\mxsiexpdp\M} } } */, /* { dg-final { scan-assembler {\mxsiexpqp\M} } } */, /* { dg-final { scan-assembler {\mxsxexpdp\M} } } */, /* { dg-final { scan-assembler {\mxsxexpqp\M} } } */, /* { dg-final { scan-assembler {\mxsxsigdp\M} } } */, /* { dg-final { scan-assembler {\mxsxsigqp\M} } } */, and 10 more.
