# Research: sources/gcc/gcc/config/i386/gnu-user-common.h

## Purpose
This header defines behavior shared by i386 and x86-64 GNU-user targets. It sets ABI defaults, preprocessor and `cc1` specs, math-related endfile handling, stack checking, and split-stack capability rules.

## Important APIs/data structures
- `DEFAULT_PCC_STRUCT_RETURN`
- `TARGET_TLS_DIRECT_SEG_REFS_DEFAULT`
- `TARGET_OS_CPP_BUILTINS()`
- `CPP_SPEC`, `GNU_USER_TARGET_CC1_SPEC`, `CC1_SPEC`
- `GNU_USER_TARGET_MATHFILE_SPEC`, `ENDFILE_SPEC`
- `TARGET_ASM_FILE_END`, `STACK_CHECK_MOVING_SP`, `STACK_CHECK_STATIC_BUILTIN`, `TARGET_CAN_SPLIT_STACK`

## Control flow
This file is macro-only:
1. Establishes i386 ABI default struct-return behavior, with comments noting that 64-bit targets disable it later in option override code.
2. Turns on direct TLS segment references by default.
3. Defines common preprocessing and `cc1` command-line fragments.
4. Extends endfile handling so `crtfastmath.o` and precision-control CRT objects are linked based on math flags such as `-ffast-math`, `-mdaz-ftz`, and `-mpc32`.
5. Enables exec-stack file-end indication, stack-check policies, and conditional split-stack support on glibc with sufficiently capable GAS.

## Dependencies
- Depends on target macros such as `GNU_USER_TARGET_OS_CPP_BUILTINS`, `GNU_USER_TARGET_ENDFILE_SPEC`, `DEFAULT_LIBC`, and `HAVE_GAS_CFI_PERSONALITY_DIRECTIVE`.
- Consumed by the GCC driver and backend target configuration logic.

## Integration points
- Shared include for GNU-user target variants like Linux/glibc and GNU/Hurd style configurations.
- Bridges driver specs, backend hooks, and library startup object selection.

## Risks
- Endfile spec strings are dense and easy to break.
- The comments show this file intentionally defers some 64-bit corrections to later target-option processing, so local changes can create mismatches.
- Split-stack enablement depends on both libc and assembler feature detection.

## Test/build signals
- Strong signals are driver-spec tests, startup-object selection tests, and target builds that exercise fast-math CRT injection and split-stack configuration.
