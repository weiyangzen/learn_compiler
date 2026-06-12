# Research: sources/gcc/gcc/config/pa/pa-hpux.h

## Purpose
This header defines HP-UX-specific behavior for the PA backend. It sets OS builtins, base type sizes, long-double behavior, linker/libc specs, unwind-library expectations, and atomic-library capability assumptions for HP-UX targets.

## Important APIs/data structures
- OS identification and ABI toggles: `TARGET_HPUX`, `HPUX_LONG_DOUBLE_LIBRARY`, `TARGET_DEFAULT`.
- Type and FP behavior: `SIZE_TYPE`, `PTRDIFF_TYPE`, `PA_LONG_DOUBLE_TYPE_SIZE`, `FLOAT_LIB_COMPARE_RETURNS_BOOL`.
- HP-UX builtins via `TARGET_OS_CPP_BUILTINS`, including `_HPUX_SOURCE`, `_INCLUDE_LONGLONG`, classic C compatibility macros, and SIO/WSIO selection.
- Driver specs: `LIB_SPEC`, `LINK_SPEC`.
- Runtime capability hooks: `DONT_HAVE_FPUTC_UNLOCKED`, `TARGET_HPUX_UNWIND_LIBRARY`, `TARGET_LIBC_HAS_FUNCTION`, `TARGET_HAVE_LIBATOMIC`, and forced `HAVE_sync_compare_and_swap*` macros when sync libcalls are enabled.

## Control flow
Preprocessing flow uses `TARGET_OS_CPP_BUILTINS` to emit different macro sets for C++, non-ISO C, traditional preprocessing, and SIO vs WSIO hardware selection. Driver flow uses the custom library and linker specs to choose archives/shared behavior and PA 1.1 library paths when relevant.

## Dependencies
- Depends on generic PA target defaults and flags such as `TARGET_SIO`, `flag_iso`, `preprocessing_trad_p`, `flag_sync_libcalls`, and PA CPU default masks.
- Uses `no_c99_libc_has_function` and generic GCC driver/spec infrastructure.

## Integration points
- Serves as the HP-UX base layer that more specific headers such as `pa-hpux1010.h` and `pa-hpux11.h` override.
- Shares external symbol handling with the PA backend through functions declared in `pa-protos.h`.
- Influences front-end visible macros, runtime library selection, and whether GCC expects libcalls or libatomic for atomic operations.

## Risks
- This file mixes preprocessor compatibility hacks, ABI type sizing, and linker behavior; regressions can show up in headers, runtime linking, or binary interface compatibility.
- Forcing `HAVE_sync_compare_and_swap*` based on `flag_sync_libcalls` is a deliberate workaround so predefined atomic macros are emitted. If the underlying libcall support changes, this can become inaccurate.

## Test/build signals
- Good signals include correct HP-UX predefined macros, successful linking with expected libraries, and correct long-double / atomic builtin behavior.
- System-header compatibility tests are especially important because many builtins here exist to placate HP-UX headers.
