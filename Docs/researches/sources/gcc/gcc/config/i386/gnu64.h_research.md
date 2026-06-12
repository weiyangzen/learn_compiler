# Research: sources/gcc/gcc/config/i386/gnu64.h

## Purpose
This header supplies GNU-system specifics for x86-64-family ELF targets, including linker emulation names, dynamic linker paths for 32/64/x32 ABIs, and the startup-file selection logic used when producing executables and PIE binaries.

## Important APIs/data structures
- `GNU_USER_LINK_EMULATION32`, `GNU_USER_LINK_EMULATION64`, `GNU_USER_LINK_EMULATIONX32`
- `GNU_USER_DYNAMIC_LINKER32`, `GNU_USER_DYNAMIC_LINKER64`, `GNU_USER_DYNAMIC_LINKERX32`
- `STARTFILE_SPEC`

## Control flow
1. Declares the three linker emulation names used by higher-level GNU-user64 logic.
2. Declares dynamic linker paths for the i386, x86-64, and x32 ABIs.
3. Defines `STARTFILE_SPEC`, with separate variants depending on `HAVE_LD_PIE`, to choose among `crt0`, `crt1`, `Scrt1`, `gcrt*`, `rcrt0`, `crti`, and `crtbegin*` objects based on `-shared`, profiling flags, `-static`, and PIE/static-PIE state.

## Dependencies
- Depends on `PIE_SPEC` and `HAVE_LD_PIE`, plus the GCC driver's startfile-spec expansion.
- Designed to be consumed by `gnu-user64.h`.

## Integration points
- Directly affects how GCC constructs startup object lists for x86-64-family GNU targets.
- Must align with installed runtime startup objects and linker support.

## Risks
- `STARTFILE_SPEC` is dense and easy to regress; startup-file ordering bugs often surface only at link or runtime.
- Dynamic linker paths are OS ABI contracts.

## Test/build signals
- Strong signals are driver tests that print startfile selections for `-pie`, `-static-pie`, `-shared`, and profiling combinations across ABI modes.
