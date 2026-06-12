# Research: sources/gcc/libffi/testsuite/libffi.call/uninitialized.c

## Purpose
The file is a libffi testsuite case centered on `uninitialized.c`. It focuses on by-value struct passing or struct return handling, which is where libffi has to reproduce target-specific layout, padding, and hidden-return conventions rather than only primitive register mapping.

## Important APIs/data structures
Primary libffi entry points are `ffi_call`, `ffi_cif`, `ffi_prep_cif`, and `ffi_type`. The test binds C values to libffi descriptors such as `ffi_type_double`, `ffi_type_uchar`, and `ffi_type_uint`. File-local aggregate carriers include `test_structure_1`; these names matter because each struct is mirrored into an `ffi_type` element array before libffi can pass or return it correctly. Behavioral reference points come from helper functions `struct1`, which provide the native oracle that the libffi-mediated path is compared against. Supporting C-library calls include `exit`, `free`, and `malloc`, mainly for printing, allocation, or simple value computation inside the oracle function.

## Control flow
Execution starts in `main`, configures the libffi call interface, and then compares against helper logic in `struct1`. The setup phase uses `ffi_prep_cif` to populate an `ffi_cif` with the chosen ABI, argument descriptors, and return descriptor before issuing `ffi_call`. Each phase is guarded with `CHECK(...)`, so the test aborts immediately on setup failures, mismatched arguments, or incorrect results.

## Dependencies
Direct source dependencies are `ffitest.h`. That harness header supplies the `CHECK` macro, ABI-selection macros like `FFI_DEFAULT_ABI`, `ABI_NUM`, and `ABI_ATTR`, formatting helpers, and the libffi declarations used throughout the test. Heap allocation is used only to obtain an adequately aligned result buffer for returned structs, so correctness depends on the host allocator preserving the alignment guarantees required by the aggregate under test. Testsuite integration also depends on DejaGnu directives embedded in comments, including `dg-do run `.

## Integration points
The file plugs into the `libffi.call` testsuite lane, so its main integration surface is the `ffi_cif` setup that drives a normal outbound foreign call. When the source uses `FFI_DEFAULT_ABI`, it is explicitly checking the target's default application binary interface rather than a custom convention.

## Risks
Aggregate tests are exposed to layout and calling-convention drift. Padding, hidden sret pointers, small-struct register packing, and alignment-sensitive field placement can all break even when primitive calls pass. The point of the test is to catch stale or partially initialized aggregate state. Any backend that leaves padding or trailing return bytes untouched can produce nondeterministic failures here.

## Test/build signals
DejaGnu directives present in comments include `dg-do run `. The primary success condition is a clean test execution, not just successful compilation. Every setup call is wrapped in `CHECK`, which means the file treats libffi preparation failures as first-class test failures.
