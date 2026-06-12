# Research: sources/gcc/gcc/config/openbsd.h

## Purpose
This is the shared base configuration header for OpenBSD targets. It defines common include-path behavior, preprocessor builtins, driver specs, library/link defaults, libc capability hooks, and assembler declaration macros that architecture-specific OpenBSD targets inherit unless they opt out.

## Important APIs/data structures
- `OPENBSD_NATIVE` branch rewrites `INCLUDE_DEFAULTS` and `STANDARD_STARTFILE_PREFIX` for in-tree native builds.
- Preprocessor builtin macros `OPENBSD_OS_CPP_BUILTINS`, `OPENBSD_OS_CPP_BUILTINS_ELF`, and `OPENBSD_OS_CPP_BUILTINS_LP64` emit OpenBSD, Unix, ELF, and LP64 predefined macros/assertions.
- `OBSD_CPP_SPEC` extends driver CPP specs with `-posix` and `-pthread` handling and optionally composes with `CPP_CPU_SPEC`.
- `LIB_SPEC` is set to `OBSD_LIB_SPEC`, pulling in pthread/libc link behavior from `openbsd-libpthread.h`.
- Conditional `ASM_SPEC`, `LINK_EH_SPEC`, and `AS_NEEDS_DASH_FOR_PIPED_INPUT` define OpenBSD assembler/linker defaults for targets that do not already provide correct specs.
- `TARGET_LIBC_HAS_FUNCTION` is redirected to `default_libc_has_function`, overriding older generic defaults.
- Assembler declaration macros such as `TYPE_ASM_OP`, `SIZE_ASM_OP`, `SET_ASM_OP`, `GLOBAL_ASM_OP`, `ASM_DECLARE_FUNCTION_NAME`, `ASM_DECLARE_FUNCTION_SIZE`, `ASM_DECLARE_OBJECT_NAME`, and `ASM_FINISH_DECLARE_OBJECT` implement ELF-style `.type`/`.size` emission for OpenBSD toolchains.

## Control flow
This header is consumed declaratively during target configuration. Inclusion first optionally adjusts native include/startfile paths, then defines preprocessor builtin helpers and driver specs, and finally installs assembler declaration behavior for targets that do not override those pieces themselves.

At compile time, GCC target code invokes the builtin macros to predefine OpenBSD-specific symbols. At assembly emission time, the declaration macros arrange for functions and objects to receive `.type`, `.size`, and label directives in the OpenBSD-preferred format.

## Dependencies
- Assumes inclusion into GCC target configuration with architecture-specific guards such as `OBSD_HAS_CORRECT_SPECS`, `OBSD_OLD_GAS`, `OBSD_HAS_DECLARE_FUNCTION_NAME`, `OBSD_HAS_DECLARE_FUNCTION_SIZE`, and `OBSD_HAS_DECLARE_OBJECT`.
- Expects `OBSD_LIB_SPEC` to have been defined, typically by `openbsd-libpthread.h`.
- Depends on standard GCC target macros and helpers for builtins, asm output, declaration sizing, and compile-driver spec strings.

## Integration points
- Shared by many OpenBSD architecture target headers as the common policy layer.
- Couples driver behavior (`CPP_SPEC`, `LIB_SPEC`, optional `ASM_SPEC`) with assembler emission behavior (`ASM_DECLARE_*` macros).
- Front-end-specific OpenBSD files like `openbsd-d.cc` and `openbsd-rust.cc` add language metadata on top of this generic target foundation.

## Risks
- This file is heavily macro-driven and conditioned by many `OBSD_*` guards. Inclusion-order mistakes or partial overrides can silently change driver or asm behavior.
- The comment-block assumptions around declaration logic and gas support are historical and architecture-sensitive; newer assemblers or object formats might require per-arch overrides.
- `OPENBSD_NATIVE` support intentionally trims include handling and is explicitly not recommended for cross-compilers, so misuse there can produce hard-to-diagnose header path issues.

## Test/build signals
- Build signals include successful GCC configuration for OpenBSD targets and correct driver-spec/asm output generation.
- Behavioral signals would come from tests that check predefined macros, `-pthread`/`-posix` handling, and emitted `.type`/`.size` directives for functions and objects.
