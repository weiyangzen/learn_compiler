# Research: sources/gcc/libffi/testsuite/libffi.closures/cls_double_va.c

## Purpose
The file is a libffi testsuite case for Test doubles passed in variable argument lists. It combines closures with variadic call signatures, which exercises both callback dispatch and anonymous-argument decoding. The source comment classifies it under `ffi_call, closure_call`. The preserved testsuite metadata attributes the case to Blake Chaffin 6/6/2007 */.

## Important APIs/data structures
Primary libffi entry points are `ffi_arg`, `ffi_call`, `ffi_cif`, `ffi_closure`, `ffi_closure_alloc`, `ffi_prep_cif_var`, `ffi_prep_closure_loc`, and `ffi_type`. The test binds C values to libffi descriptors such as `ffi_type_double`, `ffi_type_pointer`, and `ffi_type_sint`. Behavioral reference points come from helper functions `cls_double_va_fn`, which provide the native oracle that the libffi-mediated path is compared against. Supporting C-library calls include `exit` and `printf`, mainly for printing, allocation, or simple value computation inside the oracle function. Where the source stores scalar callback results through `ffi_arg`, it is explicitly checking libffi's widening convention for narrow integer returns.

## Control flow
Execution starts in `main`, configures the libffi call interface, and then compares against helper logic in `cls_double_va_fn`. The setup phase uses `ffi_prep_cif_var`, so the fixed-argument count is established first and anonymous arguments are appended in declaration order before the invocation happens. For closure tests, `ffi_closure_alloc` reserves executable trampoline storage and `ffi_prep_closure_loc` binds that trampoline to the C callback body. Native code then calls through the generated function pointer, libffi reconstructs the argument list as `void **args`, and the callback writes the result through the response buffer. Each phase is guarded with `CHECK(...)`, so the test aborts immediately on setup failures, mismatched arguments, or incorrect results. Diagnostic `printf` calls mirror the expected value stream, which lets the DejaGnu harness validate both the numeric result and the argument-decoding path when `dg-output` directives are present.

## Dependencies
Direct source dependencies are `ffitest.h`. That harness header supplies the `CHECK` macro, ABI-selection macros like `FFI_DEFAULT_ABI`, `ABI_NUM`, and `ABI_ATTR`, formatting helpers, and the libffi declarations used throughout the test. Testsuite integration also depends on DejaGnu directives embedded in comments, including `dg-output "7.0" `, `dg-output "\nres: 4" `, `dg-output "\n7.0" `, and `dg-output "\nres: 4" `. Closure cases additionally depend on the platform supporting executable closure trampolines through libffi's allocation API.

## Integration points
The file plugs into the `libffi.closures` lane, where the generated machine-code trampoline is the key integration seam between native callers and libffi's callback dispatcher. When the source uses `FFI_DEFAULT_ABI`, it is explicitly checking the target's default application binary interface rather than a custom convention. Embedded `dg-output` directives integrate the test with DejaGnu's output matcher, so a passing run requires both correct control flow and the expected textual trace.

## Risks
Variadic coverage is inherently fragile because default promotions and named-versus-anonymous argument classification differ across ABIs; a mismatch usually appears only once fixed and variadic arguments are interleaved. Closure tests also depend on executable trampoline generation. W^X policies, unsupported closure backends, or callback frame-layout bugs can fail before the semantic checks even run.

## Test/build signals
DejaGnu directives present in comments include `dg-output "7.0" `, `dg-output "\nres: 4" `, `dg-output "\n7.0" `, and `dg-output "\nres: 4" `. The primary success condition is a clean test execution, not just successful compilation. Output matching is part of the pass criteria, so printed argument traces and result lines are intentional build signals rather than incidental debugging. Every setup call is wrapped in `CHECK`, which means the file treats libffi preparation failures as first-class test failures. Closure variants also require `ffi_closure_alloc` and `ffi_prep_closure_loc` to succeed before the semantic assertions are even reachable.
