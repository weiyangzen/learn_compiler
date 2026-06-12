# Research: sources/gcc/libffi/include/ffi_common.h

## Purpose
This is libffi's central internal header. It collects portability shims, debug/assertion helpers, alignment macros, internal function declarations, and narrow integer typedefs used across the target backends.

## Important APIs/Data Structures
Important macros include `FFI_ALIGN`, `FFI_ALIGN_DOWN`, `FFI_ASSERT`, `FFI_ASSERT_VALID_TYPE`, `LIKELY`, `UNLIKELY`, and `FFI_ASAN_NO_SANITIZE`. Important declarations are `ffi_prep_cif_machdep`, `ffi_prep_cif_machdep_var`, `ffi_prep_cif_core`, `ffi_data_to_code_pointer`, `ffi_tramp_is_present`, `open_temp_exec_file`, and the `extended_cif` struct containing `cif`, `rvalue`, and `avalue`.

## Control Flow
The header first normalizes compiler-specific behavior around `alloca`, memcpy availability, and sanitizer detection. It then conditionally enables debugging assertions, exposes alignment helpers, and finishes by declaring shared internal entry points and sized integer aliases used by backend marshalling code.

## Dependencies
It depends on `fficonfig.h` for platform feature macros and optionally `alloca.h`, `string.h`, `stdio.h`, or `inttypes.h`. Every architecture C backend in this batch includes it.

## Integration Points
The backend implementations use this header for common ABI-preparation hooks, closure/trampoline plumbing, and type-safe integer access. `extended_cif` is the common C-to-assembly handoff structure for several classic backends such as AVR32 and Blackfin.

## Risks
This file is foundational, so any portability regression here fans out across all targets. The custom integer-mode typedefs and compiler-specific `alloca` handling are especially sensitive to non-GCC and unusual vendor compilers.

## Test/Build Signals
Compilation of multiple architecture backends is the best signal because they exercise different subsets of these portability paths. Debug builds with `FFI_DEBUG` and ASan-enabled builds also validate the assertion and sanitizer branches defined here.
