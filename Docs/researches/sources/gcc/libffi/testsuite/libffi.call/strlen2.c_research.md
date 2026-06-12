# Research: sources/gcc/libffi/testsuite/libffi.call/strlen2.c

## Purpose
The file is a libffi testsuite case for Check strlen function call with additional arguments. It exercises `ffi_call` against a normal C helper that mixes pointer arguments with scalar arguments, using `strlen` as a stable oracle for argument order and integer conversion behavior. The source comment classifies it under `ffi_call`. The preserved testsuite metadata attributes the case to From the original ffitest.c */.

## Important APIs/data structures
Primary libffi entry points are `ffi_arg`, `ffi_call`, `ffi_cif`, `ffi_prep_cif`, and `ffi_type`. The test binds C values to libffi descriptors such as `ffi_type_float`, `ffi_type_pointer`, and `ffi_type_sint`. Behavioral reference points come from helper functions `my_f`, which provide the native oracle that the libffi-mediated path is compared against. Supporting C-library calls include `exit` and `strlen`, mainly for printing, allocation, or simple value computation inside the oracle function. Where the source stores scalar callback results through `ffi_arg`, it is explicitly checking libffi's widening convention for narrow integer returns.

## Control flow
Execution starts in `main`, configures the libffi call interface, and then compares against helper logic in `my_f`. The setup phase uses `ffi_prep_cif` to populate an `ffi_cif` with the chosen ABI, argument descriptors, and return descriptor before issuing `ffi_call`. Each phase is guarded with `CHECK(...)`, so the test aborts immediately on setup failures, mismatched arguments, or incorrect results.

## Dependencies
Direct source dependencies are `ffitest.h`. That harness header supplies the `CHECK` macro, ABI-selection macros like `FFI_DEFAULT_ABI`, `ABI_NUM`, and `ABI_ATTR`, formatting helpers, and the libffi declarations used throughout the test. String-oriented variants depend on the C library's `strlen` implementation only as a deterministic oracle; libffi is still the actual subject under test. Testsuite integration also depends on DejaGnu directives embedded in comments, including `dg-do run `.

## Integration points
The file plugs into the `libffi.call` testsuite lane, so its main integration surface is the `ffi_cif` setup that drives a normal outbound foreign call. Use of `ABI_NUM` or `ABI_ATTR` ties the case to the harness-level ABI-selection layer, letting the same source probe alternate calling conventions on targets that define them.

## Risks
The main risk is accidental undercoverage: each file isolates one ABI corner, so a regression outside the exact argument shape used here may still require a neighboring test to catch it.

## Test/build signals
DejaGnu directives present in comments include `dg-do run `. The primary success condition is a clean test execution, not just successful compilation. Every setup call is wrapped in `CHECK`, which means the file treats libffi preparation failures as first-class test failures.
