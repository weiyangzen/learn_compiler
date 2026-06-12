# Research: sources/gcc/gcc/config/alpha/linux-elf.h

## Purpose
This header specializes the Alpha ELF target for Linux-based GNU systems. Its main role is to define the Linux dynamic linker path, link spec, libc selection, and executable-stack file-finalization behavior.

## Important APIs/Data Structures
- `EXTRA_SPECS` publishes `elf_dynamic_linker` for use in driver specs.
- `CHOOSE_DYNAMIC_LINKER`, `GNU_USER_DYNAMIC_LINKER`, and `ELF_DYNAMIC_LINKER` compute the correct loader path for glibc vs uClibc builds.
- `LINK_SPEC` assembles the final linker command-line policy for shared, static, optimized, and dynamically linked binaries.
- `LIB_SPEC` adds `-lpthread` when needed and selects `lc` or `lc_p`.

## Control Flow
- The header resolves the default dynamic linker at preprocess time based on `DEFAULT_LIBC`.
- At driver-spec expansion time, `LINK_SPEC` selects between shared, static, and dynamic-linker branches and injects optimization defaults.
- `TARGET_ASM_FILE_END` is redirected to `file_end_indicate_exec_stack`, which tags final object metadata for executable-stack handling.

## Dependencies
- Expects GNU/Linux libc-selection macros such as `DEFAULT_LIBC`, `LIBC_GLIBC`, and `LIBC_UCLIBC`.
- Builds on the generic Alpha ELF configuration supplied by `elf.h`.

## Integration Points
- Consumed by the GCC driver when composing the Alpha Linux link line.
- Must agree with system runtime loader locations and the target’s libc configuration logic used elsewhere in GCC.

## Risks
- The file only supports glibc and uClibc in this form; unsupported `DEFAULT_LIBC` values hard-fail at preprocess time.
- Dynamic-loader paths are system contracts; stale values would produce linked binaries that fail before `main`.
- Link defaults like forced `-O1`/`-O3` in `LINK_SPEC` are unusual and can surprise maintainers if altered without matching tests.

## Test/Build Signals
- Build validation is mostly through successful driver-spec expansion and Alpha Linux link tests for shared, static, and threaded programs.
- The explicit `#error "Unsupported DEFAULT_LIBC"` is an immediate configuration-time signal for unsupported libc combinations.
