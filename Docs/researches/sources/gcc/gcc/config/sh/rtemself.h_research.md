# Research: sources/gcc/gcc/config/sh/rtemself.h

## Purpose
This header supplies SH RTEMS ELF targets with the RTEMS preprocessor identity. It is effectively the ELF-format twin of `rtems.h`, keeping user-visible OS macros aligned across SH RTEMS variants.

## Important APIs/Data Structures
- `TARGET_OS_CPP_BUILTINS()` defines `__rtems__` and asserts `system=rtems`.
- No additional types, functions, or linker hooks are defined in this file.

## Control Flow
- The macro executes during target builtin setup and injects RTEMS identity into every translation unit for the selected target.
- Behavior is unconditional once the RTEMS ELF target stack includes this header.

## Dependencies
- Depends on GCC preprocessor builtin helpers.
- Assumes the rest of the SH ELF/RTEMS configuration handles startup objects, library specs, and ABI rules.

## Integration Points
- Part of the SH RTEMS ELF target configuration.
- Ensures OS-conditioned code sees the same `__rtems__` identity regardless of whether the underlying SH RTEMS build is COFF or ELF.

## Risks
- The file is duplicated in spirit from `rtems.h`; if one changes and the other does not, the two RTEMS target families can drift.
- As with the COFF variant, missing inclusion would only show up through broken conditional compilation.

## Test/Build Signals
- Preprocessor regression tests should verify `__rtems__` and `system=rtems` on SH RTEMS ELF targets.
- There are no direct link/runtime signals beyond correct preprocessing behavior.
