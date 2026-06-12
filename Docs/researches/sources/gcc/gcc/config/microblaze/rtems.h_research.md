# Research: sources/gcc/gcc/config/microblaze/rtems.h

## Purpose
This header specializes the MicroBlaze ELF target for RTEMS. It narrows the generic MicroBlaze configuration to RTEMS-specific predefined macros and a simplified linker spec.

## Important APIs/Data Structures
- `TARGET_OS_CPP_BUILTINS()` defines `__rtems__` and asserts `system=rtems`.
- `LINK_SPEC` is redefined to keep only RTEMS-relevant linker options while preserving MicroBlaze endianness and small-data handling.

## Control Flow
The file works by overriding macros from the generic MicroBlaze target header. During preprocessing and driver spec expansion, GCC picks up the RTEMS builtin set and uses the replacement `LINK_SPEC` instead of the generic one.

## Dependencies
- Depends on the surrounding MicroBlaze target configuration for the base ELF target behavior and for options like `mbig-endian`, `mlittle-endian`, and `mxl-gp-opt`.
- Uses GCC builtin-definition helpers such as `builtin_define` and `builtin_assert`.

## Integration Points
- Front-end preprocessing sees RTEMS-specific builtins.
- Driver/linker integration changes because RTEMS omits the generic default linker script and XMD stub handling found in the base MicroBlaze configuration.

## Risks
- Because this file intentionally trims the generic `LINK_SPEC`, later additions to the base MicroBlaze linker logic can be missed here.
- RTEMS behavior depends on the correctness of these overrides; an incomplete spec can surface only at link time.

## Test/Build Signals
Signals are successful preprocessing of RTEMS macros and correct link-line generation for MicroBlaze RTEMS targets. Link tests are especially important because the main functional change is a linker-spec override.
