# Research: sources/gcc/gcc/config/mips/st.h

## Purpose
This file provides a narrow GNU/Linux configuration overlay for ST 2e / 2f targets. It changes sysroot suffix selection and startup library search paths to match the Loongson 2e/2f library layout.

## Important APIs/data structures
- `SYSROOT_SUFFIX_SPEC`: maps `-march=loongson2e` to `/2e` and `-march=loongson2f` to `/2f`.
- `STARTFILE_PREFIX_SPEC`: selects ABI-specific startup library directories for `mabi=32`, `n32`, and `64`.

## Control flow
1. During driver spec expansion, `SYSROOT_SUFFIX_SPEC` selects the architecture-specific sysroot subdirectory based on `-march`.
2. `STARTFILE_PREFIX_SPEC` then selects ABI-specific library roots for startup objects and link-time file search.

## Dependencies
- Depends on GCC driver spec processing.
- Assumes the target sysroot installs C libraries and startup objects in the `/2e` or `/2f` subdirectories and the listed ABI-specific lib directories.

## Integration points
- Driver integration for sysroot and startfile lookup.
- Runtime/toolchain filesystem integration via the exact directory layout encoded in the specs.
- Usually layered on top of a broader Linux/MIPS configuration.

## Risks
- The file only keys on `-march=loongson2e` and `-march=loongson2f`; other architecture spellings will not get a suffix from this overlay.
- Directory layout drift in the toolchain installation would cause link failures even though compilation succeeds.

## Test/build signals
- Driver traces should show `/2e` or `/2f` sysroot suffixes for the respective `-march` options.
- Link tests for all three ABIs validate `STARTFILE_PREFIX_SPEC`.
- Missing startup objects are the main regression signal.
