# Research: sources/gcc/libffi/testsuite/libffi.closures/unwindtest_ffi_call.cc

## Purpose
Companion unwind regression for the caller side of libffi: it checks that a C++ exception thrown by a native target invoked via `ffi_call` propagates correctly through libffi call glue.

## Important APIs/Data Structures
- `checking`: native target that ignores its three arguments and throws `9`.
- `ffi_prep_cif` and `ffi_call`: prepare a simple three-argument integer-return CIF and invoke the throwing function through libffi.

## Control Flow
1. Populate scalar argument descriptors and values for `signed int`, `signed short`, and `signed char`.
2. Prepare the CIF and invoke `checking` through `ffi_call` inside a C++ `try` block.
3. Catch the thrown integer and print the success banner when exception propagation survives the libffi call frame.

## Dependencies
- Depends on `ffitest.h` and C++ exception support.
- Exercises only `ffi_call`, not closures.
- Uses a minimal argument list so failures localize to unwind propagation rather than complex marshaling.

## Integration Points
- Complements `unwindtest.cc` by validating the caller-side libffi glue instead of closure-generated code.
- Useful for toolchain/back-end combinations where direct calls unwind correctly but calls routed through libffi do not.
- Models language runtimes that invoke native functions through libffi and expect exceptions to cross the boundary.

## Risks
- Unwind failures here can stem from libffi, the compiler, or target EH conventions, so diagnosis often needs backend context.
- Because the target does no computation, the file is purely about control transfer and EH metadata.
- Only integer exceptions are tested; other language-specific exception forms are outside this file’s scope.

## Test/Build Signals
- Contains DejaGNU directive `dg-output "part one OK" `.
- Includes: `ffitest.h`.
