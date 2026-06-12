# Research: sources/gcc/gcc/config/arm/rtems.h

## Purpose
This header supplies the small ARM RTEMS-on-EABI specialization layer. Its focus is predefined macros, init/fini section handling, and enum sizing policy.

## Important APIs/data structures
- `HAS_INIT_SECTION`
- `TARGET_OS_CPP_BUILTINS()`
- `ARM_DEFAULT_SHORT_ENUMS`

## Control flow
Preprocessor-only control:
- marks init section support
- defines RTEMS-specific preprocessor symbols and assertions
- chains in BPABI C++ builtins
- forces short enums off by default

## Dependencies
- Depends on `builtin_define`, `builtin_assert`, and `TARGET_BPABI_CPP_BUILTINS`.
- Assumes the surrounding ARM EABI/BPABI configuration provides the rest of the target behavior.

## Integration points
- Front-end predefined macros for RTEMS user code.
- ABI-facing enum-size policy and startup-section conventions.

## Risks
- Small policy headers are easy to overlook when ABI defaults change elsewhere.
- Enum sizing and init/fini behavior can affect runtime compatibility with RTEMS libraries and startup code.

## Test/build signals
- Preprocessor builtin tests should confirm `__rtems__` and `__USE_INIT_FINI__`.
- ABI tests around enum size are the main behavioral check.
