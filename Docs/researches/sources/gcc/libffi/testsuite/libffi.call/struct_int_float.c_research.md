# Research: sources/gcc/libffi/testsuite/libffi.call/struct_int_float.c

## Purpose
The file is a libffi testsuite case for Demonstrate structures with integers corrupting earlier floats. It focuses on by-value struct passing or struct return handling, which is where libffi has to reproduce target-specific layout, padding, and hidden-return conventions rather than only primitive register mapping. The source comment classifies it under `ffi_call`. The preserved testsuite metadata attributes the case to kellda */.

## Important APIs/data structures
Primary libffi entry points are `ffi_call`, `ffi_cif`, `ffi_prep_cif`, and `ffi_type`. The test binds C values to libffi descriptors such as `ffi_type_float` and `ffi_type_ulong`. File-local aggregate carriers include `test_structure_int_float`; these names matter because each struct is mirrored into an `ffi_type` element array before libffi can pass or return it correctly. Behavioral reference points come from helper functions `struct_int_float`, which provide the native oracle that the libffi-mediated path is compared against. Supporting C-library calls include `exit`, `fabs`, and `printf`, mainly for printing, allocation, or simple value computation inside the oracle function.

## Control flow
Execution starts in `main`, configures the libffi call interface, and then compares against helper logic in `struct_int_float`. The setup phase uses `ffi_prep_cif` to populate an `ffi_cif` with the chosen ABI, argument descriptors, and return descriptor before issuing `ffi_call`. Each phase is guarded with `CHECK(...)`, so the test aborts immediately on setup failures, mismatched arguments, or incorrect results. Diagnostic `printf` calls mirror the expected value stream, which lets the DejaGnu harness validate both the numeric result and the argument-decoding path when `dg-output` directives are present.

## Dependencies
Direct source dependencies are `ffitest.h`. That harness header supplies the `CHECK` macro, ABI-selection macros like `FFI_DEFAULT_ABI`, `ABI_NUM`, and `ABI_ATTR`, formatting helpers, and the libffi declarations used throughout the test. Floating-aggregate comparisons rely on standard floating-point support and epsilon-style tolerance rather than strict bitwise identity where the test author expected platform-sensitive rounding. Testsuite integration also depends on DejaGnu directives embedded in comments, including `dg-do run `.

## Integration points
The file plugs into the `libffi.call` testsuite lane, so its main integration surface is the `ffi_cif` setup that drives a normal outbound foreign call. Use of `ABI_NUM` or `ABI_ATTR` ties the case to the harness-level ABI-selection layer, letting the same source probe alternate calling conventions on targets that define them.

## Risks
Aggregate tests are exposed to layout and calling-convention drift. Padding, hidden sret pointers, small-struct register packing, and alignment-sensitive field placement can all break even when primitive calls pass.

## Test/build signals
DejaGnu directives present in comments include `dg-do run `. The primary success condition is a clean test execution, not just successful compilation. Every setup call is wrapped in `CHECK`, which means the file treats libffi preparation failures as first-class test failures.
