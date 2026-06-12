# Research: sources/gcc/gcc/config/s390/linux.h

## Purpose
`linux.h` defines Linux-specific GCC target configuration for S/390 and s390x. It adjusts the C type model, preprocessor behavior, assembler option rewriting, linker behavior, dynamic loader paths, stack-protector offsets, and a few libc/linkage hooks.

## Important APIs/Data Structures
- Type-model overrides:
  - `SIZE_TYPE`
  - `PTRDIFF_TYPE`
  - `WCHAR_TYPE`, `WCHAR_TYPE_SIZE`
- Preprocessor configuration:
  - `TARGET_OS_CPP_BUILTINS()`
  - `CPP_SPEC`
- Assembler driver spec:
  - `ASM_SPEC`
  - notably rewrites `-march=arch*` to older CPU names such as `z900`, `z990`, `z9-ec`, `z10`, `z196`, `zEC12`, and `z13`.
- Linker configuration:
  - `MULTILIB_DEFAULTS`
  - `GLIBC_DYNAMIC_LINKER32`, `GLIBC_DYNAMIC_LINKER64`
  - `MUSL_DYNAMIC_LINKER32`, `MUSL_DYNAMIC_LINKER64`
  - `LINK_SPEC`
- Misc target hooks/macros:
  - `TARGET_ASM_FILE_END`
  - `TARGET_THREAD_SSP_OFFSET`
  - `TARGET_ALTERNATE_LONG_DOUBLE_MANGLING`
  - `TARGET_LIBC_HAS_FUNCTION`
  - `TARGET_BINDS_LOCAL_P`

## Control Flow
- When GCC is configured for S/390 Linux, this header overrides generic defaults during target setup.
- `TARGET_OS_CPP_BUILTINS()` defers to `GNU_USER_TARGET_OS_CPP_BUILTINS()`, so Linux/GNU user-space predefined macros come from the shared GNU-user layer.
- `ASM_SPEC` rewrites newer architectural `-march=arch*` names to classic CPU names to preserve compatibility with older binutils.
- `LINK_SPEC` branches over `-m31` vs `-m64`, shared vs static vs static PIE, dynamic-linker selection, and `-rdynamic`.
- If the target libc provides stack smashing protection, `TARGET_THREAD_SSP_OFFSET` selects a thread-pointer offset based on 31-bit vs 64-bit mode.

## Dependencies
- Assumes Linux userland and GNU-user conventions.
- Relies on target variables/macros such as `TARGET_64BIT`, `DEFAULT_TARGET_64BIT`, `GNU_USER_DYNAMIC_LINKER32`, and `GNU_USER_DYNAMIC_LINKER64`.
- Integrates with GCC’s generic helpers like `file_end_indicate_exec_stack`, `gnu_libc_has_function`, and `default_binds_local_p_2`.

## Integration Points
- Sits at the OS layer beneath the broader S/390 target: backend code chooses instructions, while this header chooses Linux ABI and driver behavior.
- Coordinates with assembler and linker toolchains by rewriting architecture names and choosing emulations/loaders.
- Influences generated C/C++ ABI through `SIZE_TYPE`, `PTRDIFF_TYPE`, and long-double mangling policy.

## Risks
- The 31-bit `SIZE_TYPE` override is explicitly called out as an ABI oddity that cannot change; any accidental drift would break compatibility.
- `ASM_SPEC` currently maps only through `arch11`; newer `arch*` names would need updates to preserve older-binutils compatibility.
- Dynamic-linker and linker-spec macros are distribution/ABI sensitive; mistakes here fail at link or runtime rather than in frontend compilation.
- The stack-protector offset must stay aligned with glibc TLS layout on both s390 and s390x.

## Test/Build Signals
- Good coverage signals include:
  - driver tests for `-m31`, `-m64`, `-shared`, `-static`, `-static-pie`,
  - assembler-spec tests showing `-march=arch*` rewriting,
  - preprocessing tests for `-posix` and `-pthread`,
  - ABI sanity checks for `sizeof(size_t)`, `ptrdiff_t`, and wchar settings,
  - SSP tests confirming the expected thread-pointer offsets in generated references.

