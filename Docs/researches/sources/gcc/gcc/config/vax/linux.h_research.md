# Research: sources/gcc/gcc/config/vax/linux.h

## Purpose
This file adapts the VAX target to Linux ELF userland conventions by setting OS predefines, target defaults, assembler/linker specs, and wide-character type choices.

## Important APIs/data structures
- `TARGET_OS_CPP_BUILTINS()` delegates to `GNU_USER_TARGET_OS_CPP_BUILTINS()`.
- `TARGET_DEFAULT` enables `MASK_QMATH | MASK_G_FLOAT`.
- `TARGET_BSD_DIVMOD` is cleared so libgcc uses standard rather than BSD symbol names.
- `CPP_SPEC`, `ASM_SPEC`, and `LINK_SPEC` define Linux-specific driver behavior.
- `WCHAR_TYPE` and `WCHAR_TYPE_SIZE` pin wide-character ABI choices.

## Control flow
- The header overrides generic VAX defaults immediately on inclusion.
- The preprocessor spec adds `_POSIX_SOURCE` and `_REENTRANT` when the corresponding driver options are present.
- The assembler spec emits `-k` for PIC modes.
- The linker spec chooses shared vs. static linkage behavior and injects `/lib/ld.so.1` as the dynamic linker for non-static executables.

## Dependencies
- Depends on generic VAX target behavior from `vax.h` and ELF behavior from the enclosing target configuration.
- Uses GCC driver-spec macros such as `FPIC_SPEC` and `endian_spec`.
- Assumes Linux userland conventions for predefines and dynamic linker path.

## Integration points
- Influences the GCC driver rather than backend RTL generation directly.
- Complements `vax.cc` library-function initialization by disabling BSD div/mod naming on Linux.
- The `TARGET_DEFAULT` bits affect codegen paths selected in `vax.cc`, especially `TARGET_QMATH` and `TARGET_G_FLOAT`.

## Risks
- Driver specs here are ABI- and environment-sensitive; incorrect linker or assembler flags can break every produced binary even if backend compilation succeeds.
- The hard-coded dynamic linker path is a portability point.
- Changing target defaults changes generated code shape globally for Linux/VAX, not just option parsing.

## Test/build signals
- Build validation is mostly compile-time inclusion and spec-string parsing.
- Practical verification should rebuild and inspect preprocessor macros, PIC assembler flags, chosen div/mod helper names, and produced ELF link lines for Linux/VAX targets.
