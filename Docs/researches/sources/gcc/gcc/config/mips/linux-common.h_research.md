# Research: sources/gcc/gcc/config/mips/linux-common.h

## Purpose
This header adapts the generic MIPS GNU-user configuration for Linux and Android ELF environments.

## Important APIs/Data Structures
- Redefines `TARGET_OS_CPP_BUILTINS()` to combine GNU-user and Android builtins while still defining `_GNU_SOURCE` for C++.
- Overrides `LINK_SPEC`, `SUBTARGET_CC1_SPEC`, `CC1PLUS_SPEC`, `LIB_SPEC`, `STARTFILE_SPEC`, and `ENDFILE_SPEC` through `LINUX_OR_ANDROID_*` selectors.
- Enables `STACK_CHECK_STATIC_BUILTIN` and defines a 32-bit/64-bit-sensitive `STACK_CHECK_PROTECT`.

## Control Flow
The macros defer to either GNU/Linux or Android-specific spec fragments depending on the active target mode. That makes this header a dispatch layer rather than a direct implementation.

## Dependencies
- Depends on previously-defined GNU-user MIPS spec fragments and Android helper macros such as `ANDROID_LINK_SPEC`, `ANDROID_CC1_SPEC`, and `ANDROID_LIB_SPEC`.

## Integration Points
- Integrates with preprocessing, cc1/cc1plus option construction, library/startup-file selection, and static stack-check lowering for Linux-family targets.

## Risks
- Dual Linux/Android dispatch means any new spec change has to stay coherent on both branches.
- The stack-check constants are ABI-width dependent and can impact generated probing code if mis-sized.

## Test/Build Signals
Signals include target builds for both GNU/Linux and Android MIPS configurations, plus spec tests confirming correct branch selection and stack-check behavior.
