# Research: sources/gcc/gcc/config/arm/linux-elf.h

## Purpose
This header configures ARM targets for older Linux ELF GNU systems outside the EABI-focused path. It provides Linux-specific library/linker specs, hard-float defaulting, profiling behavior, and stack-checking policy.

## Important APIs/data structures
- ABI/spec macros: `TARGET_DEFAULT_FLOAT_ABI`, `TARGET_ENDIAN_DEFAULT`, `TARGET_LINKER_EMULATION`, `TARGET_DEFAULT`, `SUBTARGET_EXTRA_LINK_SPEC`, `LIB_SPEC`, `LIBGCC_SPEC`, `GLIBC_DYNAMIC_LINKER`, `LINUX_TARGET_LINK_SPEC`, `LINK_SPEC`.
- Builtins and profiling hooks: `TARGET_OS_CPP_BUILTINS`, `ARM_FUNCTION_PROFILER`, `PROFILE_HOOK`, `SUBTARGET_FRAME_POINTER_REQUIRED`.
- Miscellaneous target policies: `NEED_INDICATE_EXEC_STACK`, `TARGET_BINDS_LOCAL_P`, `STACK_CHECK_STATIC_BUILTIN`.

## Control flow
- Chooses linker emulation from endianness.
- Sets Linux library and dynamic linker command-line fragments for shared/static/profiled builds.
- Forces profiling support to save/clobber link-register state and require a frame pointer when profiling is enabled.
- Replaces the default bind-local policy for COPY-relocation-sensitive symbol handling.

## Dependencies
- Depends on generic GNU user/Linux target support and ELF base configuration.
- Uses global flags such as `TARGET_ARM`, `flag_pic`, and profiling state via `crtl->profile`.
- Assumes the presence of a Linux runtime linker at `/lib/ld-linux.so.2`.

## Integration points
- Driver/linker command generation for Linux ARM non-EABI configurations.
- Front-end predefined macros via `GNU_USER_TARGET_OS_CPP_BUILTINS`.
- Prologue/epilogue generation through profiling hooks and frame-pointer requirements.

## Risks
- Hard-float defaulting here differs from Linux EABI defaults, so mixing headers or specs incorrectly would be disruptive.
- The `LIBGCC_SPEC` addition of `-lfloat` for soft-float is legacy-sensitive and easy to regress.
- Profiling support modifies low-level register and frame behavior, so ABI mistakes surface as runtime failures.

## Test/build signals
- Specs tests should validate library ordering, `-lfloat` insertion, and dynamic linker selection.
- Profiling-enabled compilation tests are useful to verify frame-pointer and clobber behavior.
- Symbol-binding and stack-checking tests help cover the less obvious policy overrides.
