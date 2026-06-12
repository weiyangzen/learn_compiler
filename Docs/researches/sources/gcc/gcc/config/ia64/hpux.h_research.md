# Research: sources/gcc/gcc/config/ia64/hpux.h

## Purpose
This is the main IA-64 HP-UX target configuration header. It encodes HP-UX ABI quirks, predefined macros, driver specs, linker/library behavior, section policy, profiling hooks, and several target hooks used by the backend.

## Important APIs/Data Structures
- ABI and frontend macros: `TARGET_HPUX`, `WCHAR_TYPE`, `WCHAR_TYPE_SIZE`, `TARGET_OS_CPP_BUILTINS`, `CPP_SPEC`, `MULTILIB_DEFAULTS`, `TARGET_DEFAULT`, `JMP_BUF_SIZE`.
- Driver/linker specs: `ASM_EXTRA_SPEC`, `STARTFILE_SPEC`, `LINK_SPEC`, `LIB_SPEC`, `MD_EXEC_PREFIX`, `MD_STARTFILE_PREFIX`.
- Hook and policy macros: `REGISTER_TARGET_PRAGMAS`, `TARGET_ASM_RELOC_RW_MASK`, `TARGET_INIT_LIBFUNCS`, `PROFILE_HOOK`, `TARGET_ASM_FUNCTION_SECTION`, and stack-checking constants.

## Control Flow
Most behavior is declarative macro expansion, but `TARGET_OS_CPP_BUILTINS()` is a real control-flow macro that emits predefined macros based on language mode and `TARGET_ILP32`. The header also switches behavior with `#ifndef HAVE_GNU_AS` and `#ifndef CROSS_DIRECTORY_STRUCTURE`, and it redirects profiling, section placement, and library setup through target hooks.

## Dependencies
It depends on GCC driver-spec parsing, IA-64 backend hooks implemented elsewhere, C-family pragma registration, ELF section machinery, and HP-UX system paths. Several macros reference helper functions defined outside this file, such as `ia64_hpux_handle_builtin_pragma`, `ia64_hpux_reloc_rw_mask`, `ia64_hpux_init_libfuncs`, `ia64_profile_hook`, and `ia64_hpux_function_section`.

## Integration Points
This header is a major integration layer between GCC's frontend, driver, assembler/linker invocation, and IA-64 backend. It also ties directly to `ia64-c.cc` by registering the HP-UX `#pragma builtin` handler.

## Risks
This file carries many fragile platform contracts at once. Wrong predefined macros break source compatibility, wrong link specs break binary construction, wrong section/profiling hooks change runtime behavior, and comments already note linker bugs that force nonstandard section choices. Drift between macro references and hook implementations is a recurring maintenance risk.

## Test/Build Signals
Signals are broad and system-level: correct predefined macros in preprocessing, correct HP-UX startup and link behavior, correct section placement, working profile emission, and successful stack-check/profiling integration. There is no self-contained test path inside the header.
