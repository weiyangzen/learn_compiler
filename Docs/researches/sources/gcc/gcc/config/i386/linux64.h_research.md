# Research: sources/gcc/gcc/config/i386/linux64.h

## Purpose
This header defines multilib Linux linker emulations and dynamic loader paths for 32-bit, 64-bit, and x32 x86 targets. It is the ABI-constant companion to the shared Linux common spec logic.

## Important APIs/Data Structures
Key macros are `GNU_USER_LINK_EMULATION32`, `GNU_USER_LINK_EMULATION64`, `GNU_USER_LINK_EMULATIONX32`, `GLIBC_DYNAMIC_LINKER32/64/X32`, and `MUSL_DYNAMIC_LINKER32/64/X32`. These constants are the essential data used by higher-level driver specs.

## Control Flow
There is no local runtime logic. The driver-spec layer selects among these constants according to ABI mode, typically `-m32`, `-m64`, or x32-related configuration.

## Dependencies
The file depends on the x86 GNU-user/Linux multilib machinery defined elsewhere. It assumes that consumers understand the `32`, `64`, and `X32` macro naming conventions.

## Integration Points
`linux64.h` works with `linux-common.h` to produce correct multilib behavior on x86-64 Linux targets. It also parallels other OS-specific multilib constant files like `kfreebsd-gnu64.h`.

## Risks
The x32 path is an easy place for latent configuration bugs because it is less commonly exercised than `-m32` and `-m64`. Loader-path or emulation mismatches can lead to failures only on specific ABI variants.

## Test/Build Signals
Multilib compile and link tests are the main signal, especially explicit validation of 32-bit, 64-bit, and x32 link commands. Runtime loader smoke tests across libc variants strengthen coverage.
