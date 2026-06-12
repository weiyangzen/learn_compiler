# Research: sources/gcc/gcc/config/frv/linux.h

## Purpose
This header overlays the generic FR-V target with Linux-specific runtime, linker, startup, and preprocessor behavior. It specializes the base FR-V configuration for glibc/Linux and FDPIC-enabled Linux userspace.

## Important APIs/data structures
- Driver defaults: `SUBTARGET_DRIVER_SELF_SPECS` forces `-mfdpic` unless `-mno-fdpic` is given.
- Runtime object specs: `STARTFILE_SPEC` and `ENDFILE_SPEC` select `crt1`/`Scrt1`/`gcrt1`, `crti`, `crtbegin*`, `crtend*`, and `crtn` variants based on `shared`, `pie`, `static`, and profiling flags.
- Linker integration: `GLIBC_DYNAMIC_LINKER`, `LINK_SPEC`, `OPTION_DEFAULT_SPECS`.
- Preprocessor hooks: `TARGET_OS_CPP_BUILTINS`.
- Section/runtime helpers: `HAS_INIT_SECTION`, `INIT_SECTION_ASM_OP`, `FINI_SECTION_ASM_OP`, `CRT_CALL_STATIC_FUNCTION`.
- libc syscall aliasing: `Twrite` is redirected to `__write`.

## Control flow
This file is entirely spec-driven:
- GCC driver processing expands the self-specs first, enabling FDPIC by default.
- Startup/endfile specs then choose the correct crt objects for profile, PIE/shared, and static modes.
- Linker invocation adds Linux dynamic-linker flags only for non-static, non-shared links.
- Front ends call `TARGET_OS_CPP_BUILTINS` to define Linux/Unix macros.
- Static constructor support uses `CRT_CALL_STATIC_FUNCTION` to emit inline assembler around `.init`/`.fini` sections.

## Dependencies
- Builds on the base FR-V target header and assumes GNU/Linux startup objects and ELF linker behavior.
- References `GNU_USER_DYNAMIC_LINKER`, `TEXT_SECTION_ASM_OP`, and other base target definitions supplied elsewhere in GCC.
- Assumes glibc path `/lib/ld.so.1` and FDPIC-capable FR-V Linux toolchains.

## Integration points
- Included as the Linux subtarget layer for FR-V GCC configuration.
- Affects all driver, startup, and preprocessor behavior for FR-V Linux targets without changing core register/ABI definitions in `frv.h`.
- The `Twrite` alias ties into trampoline/runtime helper code declared in the base header.

## Risks
- Startup-file selection is ABI-sensitive; wrong `crtbegin`/`crtend` combinations can break constructor/destructor processing.
- Defaulting to FDPIC affects code generation, multilib choice, and linker format; changing it would alter the entire Linux port’s default ABI.
- `CRT_CALL_STATIC_FUNCTION` uses hand-written assembly and assumes exact FR-V calling syntax.

## Test/build signals
- Successful FR-V Linux driver tests should show the expected startup objects and dynamic-linker flags for `-shared`, `-pie`, `-static`, and profiling builds.
- Preprocessor tests should confirm Linux builtin macros.
- Link or runtime failures around constructors/destructors are strong indicators of regressions in this file.
