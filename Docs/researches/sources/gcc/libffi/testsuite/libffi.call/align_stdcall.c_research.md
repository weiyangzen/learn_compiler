# Research: sources/gcc/libffi/testsuite/libffi.call/align_stdcall.c

## Purpose
Near-duplicate of `align_mixed.c` used to exercise the same mixed integer/double alignment path under whatever alternate ABI `ABI_NUM` maps to, commonly stdcall-style coverage on supported targets.

## Important APIs/Data Structures
- `align_arguments(int, double, int, double)`.
- `ffi_cif`, `ffi_type *args[4]`, and `void *values[4]`.
- `ABI_ATTR` and `ABI_NUM` abstract the concrete calling convention.

## Control Flow
- Prepares the CIF for four arguments and a float return.
- Invokes the function directly and through `ffi_call`.
- Requires the direct and ffi results to match exactly.

## Dependencies
- Shared libffi harness in `ffitest.h`.
- libffi call preparation and dispatch APIs.

## Integration Points
- Part of the same alignment regression cluster as `align_mixed.c`.
- The distinction is driven by external ABI configuration rather than unique local logic.

## Risks
- The file depends on the build harness to assign a meaningful alternate ABI; otherwise it largely duplicates `align_mixed.c`.
- Exact float comparison makes it a strict ABI conformance probe, not a tolerant numeric test.

## Test/Build Signals
- Prints the same success banner as `align_mixed.c`.
- Any mismatch trips `CHECK(0)`, making the failure immediate and unambiguous.
