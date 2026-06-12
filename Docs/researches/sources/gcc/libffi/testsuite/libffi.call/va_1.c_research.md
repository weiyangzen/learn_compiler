# Research: sources/gcc/libffi/testsuite/libffi.call/va_1.c

## Purpose
The file is a libffi testsuite case for Test passing struct in variable argument lists. It stresses `ffi_prep_cif_var` so libffi has to classify fixed and variadic arguments the same way the native compiler does. The source comment classifies it under `ffi_call`. The preserved testsuite metadata attributes the case to ARM Ltd. */.

## Important APIs/data structures
Primary libffi entry points are `ffi_call`, `ffi_cif`, `ffi_prep_cif_var`, and `ffi_type`. The test binds C values to libffi descriptors such as `ffi_type_double`, `ffi_type_schar`, `ffi_type_sint`, `ffi_type_slong`, `ffi_type_sshort`, `ffi_type_uchar`, `ffi_type_uint`, and `ffi_type_ulong`, with additional descriptors for the remaining arguments or fields.

## Control flow
Execution is concentrated in `main`, which configures the libffi object graph and performs the observable checks directly. The setup phase uses `ffi_prep_cif_var`, so the fixed-argument count is established first and anonymous arguments are appended in declaration order before the invocation happens. Each phase is guarded with `CHECK(...)`, so the test aborts immediately on setup failures, mismatched arguments, or incorrect results.

## Dependencies
Direct source dependencies are `ffitest.h` and `stdarg.h`. That harness header supplies the `CHECK` macro, ABI-selection macros like `FFI_DEFAULT_ABI`, `ABI_NUM`, and `ABI_ATTR`, formatting helpers, and the libffi declarations used throughout the test. Testsuite integration also depends on DejaGnu directives embedded in comments, including `dg-do run `.

## Integration points
The file plugs into the `libffi.call` testsuite lane, so its main integration surface is the `ffi_cif` setup that drives a normal outbound foreign call. When the source uses `FFI_DEFAULT_ABI`, it is explicitly checking the target's default application binary interface rather than a custom convention.

## Risks
Variadic coverage is inherently fragile because default promotions and named-versus-anonymous argument classification differ across ABIs; a mismatch usually appears only once fixed and variadic arguments are interleaved.

## Test/build signals
DejaGnu directives present in comments include `dg-do run `. The primary success condition is a clean test execution, not just successful compilation. Every setup call is wrapped in `CHECK`, which means the file treats libffi preparation failures as first-class test failures.
