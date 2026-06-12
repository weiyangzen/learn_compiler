# Research: sources/gcc/libffi/testsuite/libffi.call/longjmp.c

## Purpose
Regression test for unwinding across `ffi_call` frames with `longjmp`. It checks that jumping out of a callee invoked through libffi returns control safely to the caller's `setjmp` site.

## Important APIs/Data Structures
- Global `jmp_buf buf`.
- Functions `lev1(const char *)` and `lev2(const char *)`, where `lev2` performs `longjmp(buf, 1)`.
- One-argument CIF using `ffi_type_pointer`.

## Control Flow
- Direct path: `setjmp`, call `lev1`, `lev2` longjmps back, and the caller prints `back to main`.
- libffi path: repeats the same sequence but invokes `lev1` through `ffi_call`.
- The comments document that the direct path works broadly while the libffi path has historically failed on arm64.

## Dependencies
- `ffitest.h`, `ffi_common.h`, and `<setjmp.h>`.
- Core libffi call dispatch.

## Integration Points
- Adapted from a real upstream libffi issue report.
- Tests interaction between libffi's call frame management and nonlocal control flow used by embedders.

## Risks
- Nonlocal jumps across FFI frames are extremely ABI- and implementation-sensitive.
- The test does not assert on stdout text, so failures may be crashes rather than ordinary assertion trips.

## Test/Build Signals
- Printed trace distinguishes direct and ffi paths.
- The source comment explicitly captures known architecture behavior, which is a key maintenance signal.
