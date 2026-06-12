# Research: sources/gcc/gcc/config/linux.h

## Purpose
This is the central GNU/Linux configuration header shared by many GCC targets. It defines libc-selection macros, dynamic-linker choice logic, Linux builtins, musl include-path rewrites, and target hook bindings for libc capability, libm error, and fortify behavior.

## Important APIs/Data Structures
The most important interfaces are `OPTION_GLIBC_P`, `OPTION_UCLIBC_P`, `OPTION_BIONIC_P`, `OPTION_MUSL_P`, the `CHOOSE_DYNAMIC_LINKER` family, `GNU_USER_TARGET_OS_CPP_BUILTINS`, `GNU_USER_DYNAMIC_LINKER*`, and the musl-specific `INCLUDE_DEFAULTS` replacement. At the hook level, it binds `TARGET_LIBC_HAS_FUNCTION`, `TARGET_LIBM_FUNCTION_MAX_ERROR`, and `TARGET_FORTIFY_SOURCE_DEFAULT_LEVEL` to Linux helpers outside the special uClinux case.

## Control Flow
Configuration begins by mapping target options or `SINGLE_LIBC` defaults onto libc predicates. Those predicates then control builtin macro emission, dynamic-linker spec expansion, Bionic availability, and optionally the entire include-search layout for musl. Finally, the file selects either reduced uClinux hooks or normal Linux helper functions for runtime capability queries.

## Dependencies
The header depends on target-specific definitions of glibc dynamic linker paths, GCC’s option structure layout, include-directory macros from the preprocessor configuration, and declarations in `linux-protos.h`/`linux.cc`. The musl include rewrite also mirrors logic from `cppdefault.cc`, so it relies on matching directory macro semantics.

## Integration Points
This file is a major integration hub between OS ABI configuration, the driver, cpp include search, and middle-end/runtime capability hooks. Architecture-specific Linux target headers usually include or extend it rather than reimplementing libc and loader selection from scratch.

## Risks
The dynamic-linker chooser and musl include rewriting are the sharpest edges. Incorrect libc option mapping can change runtime loader paths, system header precedence, or target hooks in ways that still compile but produce unusable binaries. The split between normal Linux and `SINGLE_LIBC` uClinux handling also creates a maintenance fork that can drift.

## Test/Build Signals
Strong signals include driver tests for `-mglibc`, `-muclibc`, `-mbionic`, and `-mmusl`, preprocessor checks for `__gnu_linux__` and standard Linux builtins, include-search tests on musl targets, and backend hook behavior around libc capability and fortify defaults.
