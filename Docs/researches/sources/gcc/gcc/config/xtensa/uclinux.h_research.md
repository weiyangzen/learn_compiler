# Research: sources/gcc/gcc/config/xtensa/uclinux.h

## Purpose
This header defines the Xtensa uClinux personality. It adds a `__uClinux__` builtin, sets the target data model, forwards assembler ABI options, chooses `elf2flt`-style linking by default, disables forced PIC, and downgrades libc capability assumptions.

## Important APIs/data structures
- `TARGET_OS_CPP_BUILTINS()` wrapper around `GNU_USER_TARGET_OS_CPP_BUILTINS()` plus `builtin_define("__uClinux__")`.
- `SUBTARGET_CPP_SPEC`, `ASM_SPEC`, `LINK_SPEC`.
- `XTENSA_ALWAYS_PIC 0`.
- `TARGET_LIBC_HAS_FUNCTION no_c99_libc_has_function`.

## Control flow
Specs encode most behavior. The link spec prepends `-elf2flt` unless the user disables it explicitly, while ABI options are always forwarded. There is no runtime hook code in this header.

## Dependencies
It depends on GNU user target support and on the common Xtensa backend. The reduced libc feature hook feeds generic GCC library capability checks.

## Integration points
The header works with `xtensa.cc` for option normalization and code generation. Its `XTENSA_ALWAYS_PIC` value influences the backend’s PIC override logic, and the libc capability macro affects builtins and library expansion choices elsewhere in GCC.

## Risks
The default `elf2flt` behavior is environment-specific and could surprise users expecting direct ELF linking. The weaker libc capability model can also suppress optimizations or builtins if the underlying libc grows features not reflected here.

## Test/build signals
Driver tests that inspect linker arguments with and without `-no-elf2flt` are the clearest signal. Preprocessor tests for `__uClinux__` and compile tests that exercise C99 libc probes help validate the configuration.
