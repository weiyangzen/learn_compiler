# Research: sources/gcc/gcc/config/netbsd-stdint.h

## Purpose
This header defines the GCC target-side type mappings used to synthesize `<stdint.h>`-related integer types for NetBSD systems.

## Important APIs/data structures
- Macro type definitions for `SIG_ATOMIC_TYPE`, fixed-width integers, least-width integers, fast integers, and pointer-sized integers.
- Width-sensitive expressions use `LONG_TYPE_SIZE` and optional `CHAR_FAST8` and `SHORT_FAST16` feature macros.

## Control flow
This is pure preprocessor logic. Macro expressions select C type spellings based on target width macros so GCC’s stdint generation machinery can emit the right typedefs.

## Dependencies
- Depends on target configuration macros such as `LONG_TYPE_SIZE`, `CHAR_FAST8`, and `SHORT_FAST16`.
- Consumed by GCC’s stdint header generation path rather than by ordinary runtime code.

## Integration points
- Included by NetBSD target configuration when GCC emits or reasons about standard integer type names.
- Must stay consistent with NetBSD’s `<machine/ansi.h>` and the actual ABI widths.

## Risks
- Wrong width assumptions would misdefine standard integer types and create ABI-visible breakage.
- The `INT_FAST*` and `UINT_FAST*` choices are policy decisions; divergence from libc expectations can confuse mixed-toolchain environments.

## Test/build signals
- Validated by generated `<stdint.h>` inspection and compile tests checking `sizeof` and limits for standard integer typedefs.
- The use of conditional expressions rather than fixed strings is a signal that the header supports multiple NetBSD ABIs.

