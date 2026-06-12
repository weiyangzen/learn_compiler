# Research: sources/gcc/gcc/config/gnu-user.h

## Purpose
This header defines GCC specs and libc-related target behavior common to GNU-style userlands that use glibc or glibc-derived libraries, including startup files, end files, libc/pthread linkage, offload CRT injection, sanitizer link ordering, and related driver defaults.

## Important APIs/Data Structures
- Assembly wrappers: `ASM_APP_ON`, `ASM_APP_OFF`.
- Offload CRT fragments gated by `ENABLE_OFFLOADING`:
  - `CRTOFFLOADBEGIN`
  - `CRTOFFLOADEND`
- Startup/end-file specs:
  - `GNU_USER_TARGET_STARTFILE_SPEC`
  - `GNU_USER_TARGET_ENDFILE_SPEC`
  - `GNU_USER_TARGET_CRTI`
  - `GNU_USER_TARGET_CRTN`
- Driver specs:
  - `GNU_USER_TARGET_CC1_SPEC`
  - `CPLUSPLUS_CPP_SPEC`
  - `GNU_USER_TARGET_LIB_SPEC`
  - `GNU_USER_TARGET_LINK_GCC_C_SEQUENCE_SPEC`
  - `TARGET_F951_OPTIONS`
- Target properties:
  - `TARGET_POSIX_IO`
  - `TARGET_LIBC_HAS_FUNCTION` redirected to `gnu_libc_has_function`
- Sanitizer early-link specs when supported:
  - `LIBASAN_EARLY_SPEC`
  - `LIBHWASAN_EARLY_SPEC`
  - `LIBTSAN_EARLY_SPEC`
  - `LIBLSAN_EARLY_SPEC`

## Control Flow
This file contributes driver/spec logic rather than C++ runtime flow:
- The GCC driver expands `STARTFILE_SPEC` and `ENDFILE_SPEC` based on link mode such as shared, static, static-pie, PIE, profiling, and vtable verification flags.
- `LIB_SPEC` chooses whether to add `-lpthread` and whether libc should be `-lc` or `-lc_p`.
- `LINK_GCC_C_SEQUENCE_SPEC` changes the grouping/order of libgcc, libatomic, and libc pieces depending on static versus shared linking.
- Sanitizer specs inject preinit objects and, for static variants, force whole-archive linking around the sanitizer libraries.
- `TARGET_F951_OPTIONS` tells the Fortran frontend to preinclude `math-vector-fortran.h` when standard includes are enabled.

## Dependencies
- Depends on many driver-time macros being defined elsewhere, including `PIE_SPEC`, `LINK_LIBATOMIC_SPEC`, `LD_STATIC_OPTION`, `LD_DYNAMIC_OPTION`, and linker capability macros such as `HAVE_LD_EH_FRAME_HDR`, `HAVE_LD_AS_NEEDED`, and `HAVE_LD_STATIC_DYNAMIC`.
- Tied to GCC's spec-language expansion engine and startup object naming conventions.

## Integration Points
- Shared by many target configurations as the baseline GNU userspace policy layer.
- Provides the hooks that let offloading-enabled targets inject `crtoffloadbegin` and `crtoffloadend` around OpenMP/OpenACC links.
- Couples frontend defaults, driver specs, libc probing, sanitizer runtime linkage, and startup-object selection into one target include file.

## Risks
- Spec strings are dense and order-sensitive; small edits can change startup object order or sanitizer semantics in ways that only appear at link or runtime.
- The header assumes glibc-like object availability and naming; reuse on partially compatible environments risks silent mislinking.
- Offload CRT hooks are conditional on `ENABLE_OFFLOADING`; mismatched build settings could omit required registration objects.

## Test/Build Signals
- Linker integration tests across shared/static/static-pie/PIE/profile modes are the primary signals.
- Sanitizer, pthread, and Fortran preinclude behavior are all indirectly controlled here and should be covered by target-driver regression tests.
- Macro drift against linker-capability definitions usually surfaces at compile time or as malformed driver specs.
