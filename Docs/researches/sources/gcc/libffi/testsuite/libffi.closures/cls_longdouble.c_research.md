# Research: sources/gcc/libffi/testsuite/libffi.closures/cls_longdouble.c

## Purpose
The file is a libffi testsuite case for Check long double arguments. It is a scalar closure conformance check that compares native direct-call behavior with the behavior of code emitted by libffi. The source comment classifies it under `ffi_call, closure_call`. The preserved testsuite metadata attributes the case to Blake Chaffin */.

## Important APIs/data structures
Primary libffi entry points are `ffi_call`, `ffi_cif`, `ffi_closure`, `ffi_closure_alloc`, `ffi_prep_cif`, `ffi_prep_closure_loc`, and `ffi_type`. The test binds C values to libffi descriptors such as `ffi_type_longdouble`. Behavioral reference points come from helper functions `cls_ldouble_fn` and `cls_ldouble_gn`, which provide the native oracle that the libffi-mediated path is compared against. Supporting C-library calls include `printf`, mainly for printing, allocation, or simple value computation inside the oracle function.

## Control flow
Execution starts in `main`, configures the libffi call interface, and then compares against helper logic in `cls_ldouble_fn` and `cls_ldouble_gn`. The setup phase uses `ffi_prep_cif` to populate an `ffi_cif` with the chosen ABI, argument descriptors, and return descriptor before issuing `ffi_call`. For closure tests, `ffi_closure_alloc` reserves executable trampoline storage and `ffi_prep_closure_loc` binds that trampoline to the C callback body. Native code then calls through the generated function pointer, libffi reconstructs the argument list as `void **args`, and the callback writes the result through the response buffer. Each phase is guarded with `CHECK(...)`, so the test aborts immediately on setup failures, mismatched arguments, or incorrect results. Diagnostic `printf` calls mirror the expected value stream, which lets the DejaGnu harness validate both the numeric result and the argument-decoding path when `dg-output` directives are present.

## Dependencies
Direct source dependencies are `ffitest.h`. That harness header supplies the `CHECK` macro, ABI-selection macros like `FFI_DEFAULT_ABI`, `ABI_NUM`, and `ABI_ATTR`, formatting helpers, and the libffi declarations used throughout the test. Testsuite integration also depends on DejaGnu directives embedded in comments, including `dg-output "1 2 3 4 5 6 7 8: 36" `, `dg-output "\nres: 36" `, `dg-output "\n1 2 3 4 5 6 7 8: 36" `, and `dg-output "\nres: 36" `. Closure cases additionally depend on the platform supporting executable closure trampolines through libffi's allocation API.

## Integration points
The file plugs into the `libffi.closures` lane, where the generated machine-code trampoline is the key integration seam between native callers and libffi's callback dispatcher. When the source uses `FFI_DEFAULT_ABI`, it is explicitly checking the target's default application binary interface rather than a custom convention. Embedded `dg-output` directives integrate the test with DejaGnu's output matcher, so a passing run requires both correct control flow and the expected textual trace.

## Risks
Closure tests also depend on executable trampoline generation. W^X policies, unsupported closure backends, or callback frame-layout bugs can fail before the semantic checks even run. Long-double cases are particularly target-sensitive because size, alignment, and split-register rules vary across platforms and can diverge from `double` behavior.

## Test/build signals
DejaGnu directives present in comments include `dg-output "1 2 3 4 5 6 7 8: 36" `, `dg-output "\nres: 36" `, `dg-output "\n1 2 3 4 5 6 7 8: 36" `, and `dg-output "\nres: 36" `. The primary success condition is a clean test execution, not just successful compilation. Output matching is part of the pass criteria, so printed argument traces and result lines are intentional build signals rather than incidental debugging. Every setup call is wrapped in `CHECK`, which means the file treats libffi preparation failures as first-class test failures. Closure variants also require `ffi_closure_alloc` and `ffi_prep_closure_loc` to succeed before the semantic assertions are even reachable.
