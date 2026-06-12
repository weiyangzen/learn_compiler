# Research: sources/gcc/libffi/testsuite/libffi.call/return_ul.c

## Purpose
The file is a libffi testsuite case for Check if unsigned long as return type is handled correctly. It validates `ffi_call` result marshaling for a small scalar return type and checks that the callee-visible values survive the ABI boundary unchanged or with the expected arithmetic transformation. The source comment classifies it under `ffi_call`. The preserved testsuite metadata attributes the case to <kaffeetisch at gmx dot de> 20060724 */.

## Important APIs/data structures
Primary libffi entry points are `ffi_arg`, `ffi_call`, `ffi_cif`, `ffi_prep_cif`, and `ffi_type`. The test binds C values to libffi descriptors such as `ffi_type_ulong`. Behavioral reference points come from helper functions `return_ul`, which provide the native oracle that the libffi-mediated path is compared against. Supporting C-library calls include `exit` and `printf`, mainly for printing, allocation, or simple value computation inside the oracle function. Where the source stores scalar callback results through `ffi_arg`, it is explicitly checking libffi's widening convention for narrow integer returns.

## Control flow
Execution starts in `main`, configures the libffi call interface, and then compares against helper logic in `return_ul`. The setup phase uses `ffi_prep_cif` to populate an `ffi_cif` with the chosen ABI, argument descriptors, and return descriptor before issuing `ffi_call`. Each phase is guarded with `CHECK(...)`, so the test aborts immediately on setup failures, mismatched arguments, or incorrect results. Diagnostic `printf` calls mirror the expected value stream, which lets the DejaGnu harness validate both the numeric result and the argument-decoding path when `dg-output` directives are present.

## Dependencies
Direct source dependencies are `ffitest.h`. That harness header supplies the `CHECK` macro, ABI-selection macros like `FFI_DEFAULT_ABI`, `ABI_NUM`, and `ABI_ATTR`, formatting helpers, and the libffi declarations used throughout the test. Testsuite integration also depends on DejaGnu directives embedded in comments, including `dg-do run ` and `dg-output "res: 2147483647, 2147483647" `.

## Integration points
The file plugs into the `libffi.call` testsuite lane, so its main integration surface is the `ffi_cif` setup that drives a normal outbound foreign call. When the source uses `FFI_DEFAULT_ABI`, it is explicitly checking the target's default application binary interface rather than a custom convention. Embedded `dg-output` directives integrate the test with DejaGnu's output matcher, so a passing run requires both correct control flow and the expected textual trace.

## Risks
The main failure mode is ABI-specific scalar classification: a target can pass the argument correctly but still return it through the wrong register class, width, or sign-extension rule.

## Test/build signals
DejaGnu directives present in comments include `dg-do run ` and `dg-output "res: 2147483647, 2147483647" `. The primary success condition is a clean test execution, not just successful compilation. Output matching is part of the pass criteria, so printed argument traces and result lines are intentional build signals rather than incidental debugging. Every setup call is wrapped in `CHECK`, which means the file treats libffi preparation failures as first-class test failures.
