# Research: sources/gcc/gcc/config/rs6000/linux.h

## Purpose
This header specializes the generic rs6000 target configuration for 32-bit PowerPC Linux. It wires Linux libc selection, preprocessor defines, linker/startfile specs, endian-sensitive assembler defaults, and a few ABI/runtime capability toggles into GCC's target macro layer.

## Important APIs/data structures
- Macro predicates `OPTION_GLIBC_P`, `OPTION_UCLIBC_P`, `OPTION_BIONIC_P`, and `OPTION_MUSL_P` read either `DEFAULT_LIBC` or `global_options.x_linux_libc` depending on `SINGLE_LIBC`.
- Target hooks are rebound through macros: `TARGET_LIBC_HAS_FUNCTION` to `linux_libc_has_function`, `TARGET_LIBM_FUNCTION_MAX_ERROR` to `rs6000_linux_libm_function_max_error`, and `TARGET_FLOAT_EXCEPTIONS_ROUNDING_SUPPORTED_P` to `rs6000_linux_float_exceptions_rounding_supported_p`.
- Driver spec macros such as `CPP_OS_DEFAULT_SPEC`, `LINK_SHLIB_SPEC`, `LIB_DEFAULT_SPEC`, `STARTFILE_DEFAULT_SPEC`, `ENDFILE_DEFAULT_SPEC`, `LINK_START_DEFAULT_SPEC`, and `LINK_OS_DEFAULT_SPEC` provide GCC driver fragments for Linux builds.

## Control flow
The file is purely declarative. GCC includes it during target configuration, then later consults its macros while:
- emitting predefined macros via `TARGET_OS_CPP_BUILTINS()`,
- composing assembler and linker command lines,
- deciding whether libc/libm features are assumed available,
- selecting ABI details such as structure return behavior and static stack checking.
Endianness branches choose `DEFAULT_ASM_ENDIAN` and `LINK_OS_LINUX_EMUL`.

## Dependencies
- Depends on rs6000 target globals and helper functions such as `rs6000_abi_name`, `global_options`, `linux_libc_has_function`, and `rs6000_linux_libm_function_max_error`.
- Uses generic GNU/Linux driver macros like `GNU_USER_TARGET_OS_CPP_BUILTINS`, `GNU_USER_DYNAMIC_LINKER`, and `TARGET_OS_SYSV_CPP_BUILTINS`.
- Relies on compile-time libc version macros for `RS6000_GLIBC_ATOMIC_FENV`.

## Integration points
- Consumed by GCC's rs6000 backend and driver when `RS6000_ABI_NAME` is `"linux"`.
- Affects preprocessor-visible macros for user code (`PPC`, `powerpc`, builtin asserts).
- Interacts with profiling, stack protector, long-double defaults, and relocation handling in the wider rs6000 backend.

## Risks
- The file hard-codes Linux assumptions such as `_mcount`, glibc TLS stack protector offsets, and 32-bit inability to save/restore 64-bit registers.
- Spec-string mistakes here would break linking or silently select the wrong dynamic linker/emulation.
- The AIX structure-return compatibility define is deliberate but surprising; changing it would be an ABI break.

## Test/build signals
- Build-time signals are mostly macro-driven: `TARGET_DEFAULT`, `TARGET_GLIBC_MAJOR/MINOR`, `TARGET_DEFAULT_LONG_DOUBLE_128`, and `TARGET_LIBC_PROVIDES_SSP`.
- Useful validation comes from GCC driver/spec tests that inspect predefined macros, linker emulation, dynamic linker paths, and 32-bit Linux ABI behavior.
- Any failures in libgcc/glibc integration, stack protector support, or floating-point environment support would likely trace back through these definitions.
