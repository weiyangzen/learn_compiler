# Research: sources/gcc/libffi/testsuite/libffi.closures/cls_many_mixed_float_double.c

## Purpose
The file is a libffi testsuite case for Check register allocation for closure calls with many float and double arguments. It is a scalar closure conformance check that compares native direct-call behavior with the behavior of code emitted by libffi. The source comment classifies it under `closure_call`. The preserved testsuite metadata attributes the case to <david.schneider@picle.org> */.

## Important APIs/data structures
Primary libffi entry points are `ffi_cif`, `ffi_closure`, `ffi_closure_alloc`, `ffi_closure_free`, `ffi_prep_cif`, `ffi_prep_closure_loc`, and `ffi_type`. The test binds C values to libffi descriptors such as `ffi_type_double` and `ffi_type_float`. Behavioral reference points come from helper functions `cls_mixed_float_double_fn`, which provide the native oracle that the libffi-mediated path is compared against. Supporting C-library calls include `exit` and `fabs`, mainly for printing, allocation, or simple value computation inside the oracle function.

## Control flow
Execution starts in `main`, configures the libffi call interface, and then compares against helper logic in `cls_mixed_float_double_fn`. For closure tests, `ffi_closure_alloc` reserves executable trampoline storage and `ffi_prep_closure_loc` binds that trampoline to the C callback body. Native code then calls through the generated function pointer, libffi reconstructs the argument list as `void **args`, and the callback writes the result through the response buffer. The verification phase uses ``for` loops` to cover multiple values instead of a single spot check, which increases the chance of exposing register-class or sign-extension regressions. Each phase is guarded with `CHECK(...)`, so the test aborts immediately on setup failures, mismatched arguments, or incorrect results.

## Dependencies
Direct source dependencies are `ffitest.h`, `float.h`, and `math.h`. That harness header supplies the `CHECK` macro, ABI-selection macros like `FFI_DEFAULT_ABI`, `ABI_NUM`, and `ABI_ATTR`, formatting helpers, and the libffi declarations used throughout the test. Heap allocation is used only to obtain an adequately aligned result buffer for returned structs, so correctness depends on the host allocator preserving the alignment guarantees required by the aggregate under test. Floating-aggregate comparisons rely on standard floating-point support and epsilon-style tolerance rather than strict bitwise identity where the test author expected platform-sensitive rounding. Testsuite integration also depends on DejaGnu directives embedded in comments, including `dg-do run `. Closure cases additionally depend on the platform supporting executable closure trampolines through libffi's allocation API.

## Integration points
The file plugs into the `libffi.closures` lane, where the generated machine-code trampoline is the key integration seam between native callers and libffi's callback dispatcher. When the source uses `FFI_DEFAULT_ABI`, it is explicitly checking the target's default application binary interface rather than a custom convention.

## Risks
Closure tests also depend on executable trampoline generation. W^X policies, unsupported closure backends, or callback frame-layout bugs can fail before the semantic checks even run.

## Test/build signals
DejaGnu directives present in comments include `dg-do run `. The primary success condition is a clean test execution, not just successful compilation. Every setup call is wrapped in `CHECK`, which means the file treats libffi preparation failures as first-class test failures. Closure variants also require `ffi_closure_alloc` and `ffi_prep_closure_loc` to succeed before the semantic assertions are even reachable.
