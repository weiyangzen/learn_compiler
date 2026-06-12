# Research: sources/gcc/libffi/testsuite/libffi.call/va_3.c

## Purpose
The file is a libffi testsuite case for Test function with multiple fixed args and variable argument list. It stresses `ffi_prep_cif_var` so libffi has to classify fixed and variadic arguments the same way the native compiler does. The source comment classifies it under `ffi_call`. The preserved testsuite metadata attributes the case to ARM Ltd., Oracle */.

## Important APIs/data structures
Primary libffi entry points are `ffi_arg`, `ffi_call`, `ffi_cif`, `ffi_prep_cif_var`, and `ffi_type`. The test binds C values to libffi descriptors such as `ffi_type_double`, `ffi_type_float`, `ffi_type_schar`, `ffi_type_sint`, `ffi_type_slong`, `ffi_type_uint`, and `ffi_type_ulong`. Behavioral reference points come from helper functions `test_fn`, which provide the native oracle that the libffi-mediated path is compared against. Supporting C-library calls include `printf`, mainly for printing, allocation, or simple value computation inside the oracle function. Where the source stores scalar callback results through `ffi_arg`, it is explicitly checking libffi's widening convention for narrow integer returns.

## Control flow
Execution starts in `main`, configures the libffi call interface, and then compares against helper logic in `test_fn`. The setup phase uses `ffi_prep_cif_var`, so the fixed-argument count is established first and anonymous arguments are appended in declaration order before the invocation happens. Each phase is guarded with `CHECK(...)`, so the test aborts immediately on setup failures, mismatched arguments, or incorrect results. Diagnostic `printf` calls mirror the expected value stream, which lets the DejaGnu harness validate both the numeric result and the argument-decoding path when `dg-output` directives are present.

## Dependencies
Direct source dependencies are `ffitest.h` and `stdarg.h`. That harness header supplies the `CHECK` macro, ABI-selection macros like `FFI_DEFAULT_ABI`, `ABI_NUM`, and `ABI_ATTR`, formatting helpers, and the libffi declarations used throughout the test. Testsuite integration also depends on DejaGnu directives embedded in comments, including `dg-do run `, `dg-output "1 2.000000 uc=9 sc=10 11 12 13 14 15 16 2.120000 3.130000" `, and `dg-output "\nres: 42" `.

## Integration points
The file plugs into the `libffi.call` testsuite lane, so its main integration surface is the `ffi_cif` setup that drives a normal outbound foreign call. When the source uses `FFI_DEFAULT_ABI`, it is explicitly checking the target's default application binary interface rather than a custom convention. Embedded `dg-output` directives integrate the test with DejaGnu's output matcher, so a passing run requires both correct control flow and the expected textual trace.

## Risks
Variadic coverage is inherently fragile because default promotions and named-versus-anonymous argument classification differ across ABIs; a mismatch usually appears only once fixed and variadic arguments are interleaved.

## Test/build signals
DejaGnu directives present in comments include `dg-do run `, `dg-output "1 2.000000 uc=9 sc=10 11 12 13 14 15 16 2.120000 3.130000" `, and `dg-output "\nres: 42" `. The primary success condition is a clean test execution, not just successful compilation. Output matching is part of the pass criteria, so printed argument traces and result lines are intentional build signals rather than incidental debugging. Every setup call is wrapped in `CHECK`, which means the file treats libffi preparation failures as first-class test failures.
