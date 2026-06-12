# Research: sources/gcc/libffi/testsuite/libffi.closures/cls_16byte.c

## Purpose
The file is a libffi testsuite case for Check structure passing with different structure size. It checks closure-side struct marshaling, especially for awkward aggregate sizes that often expose platform-specific register packing and stack alignment bugs. The source comment classifies it under `ffi_call, closure_call`. The preserved testsuite metadata attributes the case to <andreast@gcc.gnu.org> 20030828 */.

## Important APIs/data structures
Primary libffi entry points are `ffi_call`, `ffi_cif`, `ffi_closure`, `ffi_closure_alloc`, `ffi_prep_cif`, `ffi_prep_closure_loc`, and `ffi_type`. The test binds C values to libffi descriptors such as `ffi_type_double` and `ffi_type_sint`. File-local aggregate carriers include `cls_struct_16byte`; these names matter because each struct is mirrored into an `ffi_type` element array before libffi can pass or return it correctly. Behavioral reference points come from helper functions `cls_struct_16byte_fn` and `cls_struct_16byte_gn`, which provide the native oracle that the libffi-mediated path is compared against. Supporting C-library calls include `exit` and `printf`, mainly for printing, allocation, or simple value computation inside the oracle function.

## Control flow
Execution starts in `main`, configures the libffi call interface, and then compares against helper logic in `cls_struct_16byte_fn` and `cls_struct_16byte_gn`. The setup phase uses `ffi_prep_cif` to populate an `ffi_cif` with the chosen ABI, argument descriptors, and return descriptor before issuing `ffi_call`. For closure tests, `ffi_closure_alloc` reserves executable trampoline storage and `ffi_prep_closure_loc` binds that trampoline to the C callback body. Native code then calls through the generated function pointer, libffi reconstructs the argument list as `void **args`, and the callback writes the result through the response buffer. Each phase is guarded with `CHECK(...)`, so the test aborts immediately on setup failures, mismatched arguments, or incorrect results. Diagnostic `printf` calls mirror the expected value stream, which lets the DejaGnu harness validate both the numeric result and the argument-decoding path when `dg-output` directives are present.

## Dependencies
Direct source dependencies are `ffitest.h`. That harness header supplies the `CHECK` macro, ABI-selection macros like `FFI_DEFAULT_ABI`, `ABI_NUM`, and `ABI_ATTR`, formatting helpers, and the libffi declarations used throughout the test. Testsuite integration also depends on DejaGnu directives embedded in comments, including `dg-do run `, `dg-output "7 8 9 1 9 3: 8 17 12" `, `dg-output "\nres: 8 17 12" `, `dg-output "\n7 8 9 1 9 3: 8 17 12" `, and `dg-output "\nres: 8 17 12" `. Closure cases additionally depend on the platform supporting executable closure trampolines through libffi's allocation API.

## Integration points
The file plugs into the `libffi.closures` lane, where the generated machine-code trampoline is the key integration seam between native callers and libffi's callback dispatcher. When the source uses `FFI_DEFAULT_ABI`, it is explicitly checking the target's default application binary interface rather than a custom convention. Embedded `dg-output` directives integrate the test with DejaGnu's output matcher, so a passing run requires both correct control flow and the expected textual trace.

## Risks
Closure tests also depend on executable trampoline generation. W^X policies, unsupported closure backends, or callback frame-layout bugs can fail before the semantic checks even run.

## Test/build signals
DejaGnu directives present in comments include `dg-do run `, `dg-output "7 8 9 1 9 3: 8 17 12" `, `dg-output "\nres: 8 17 12" `, `dg-output "\n7 8 9 1 9 3: 8 17 12" `, and `dg-output "\nres: 8 17 12" `. The primary success condition is a clean test execution, not just successful compilation. Output matching is part of the pass criteria, so printed argument traces and result lines are intentional build signals rather than incidental debugging. Every setup call is wrapped in `CHECK`, which means the file treats libffi preparation failures as first-class test failures. Closure variants also require `ffi_closure_alloc` and `ffi_prep_closure_loc` to succeed before the semantic assertions are even reachable.
