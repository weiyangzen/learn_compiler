# Research: sources/gcc/gcc/config/i386/openbsdelf.h

## Purpose
This header defines the OpenBSD ELF target overlay for the i386/x86 backend. It configures OS builtins, debugger register maps, core C type definitions, calling-convention compatibility, assembler comment syntax, profiling emission, linker specs, startup/end files, and execute-stack support.

## Important APIs/Data Structures
Key interfaces are `TARGET_OS_CPP_BUILTINS`, `DEBUGGER_REGNO`, `SIZE_TYPE`, `PTRDIFF_TYPE`, `WCHAR_TYPE`, `WCHAR_TYPE_SIZE`, `WINT_TYPE`, `DEFAULT_PCC_STRUCT_RETURN`, `ASM_COMMENT_START`, `ASM_APP_ON`, `ASM_APP_OFF`, `SUBALIGN_LOG`, `FUNCTION_PROFILER`, `LINK_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `OBSD_HAS_CORRECT_SPECS`, and `HAVE_ENABLE_EXECUTE_STACK`.

## Control Flow
The preprocessor builtin block delegates to `OPENBSD_OS_CPP_BUILTINS`. Profiling code generation branches on `flag_pic`, and driver expansion uses the OpenBSD-specific startfile, endfile, entry-point, shared-library, and dynamic-linker rules.

## Dependencies
It depends on the generic x86 backend, OpenBSD builtin helpers, debugger map arrays, and GCC driver-spec expansion. The type definitions also rely on agreement with OpenBSD system headers.

## Integration Points
This file is the main OpenBSD-specific target layer for x86. It connects compiler builtins, debug-info register numbering, ABI choices, profiler instrumentation, and loader/linker defaults.

## Risks
OpenBSD diverges from the ELF SVR4 defaults in a few areas, especially `DEFAULT_PCC_STRUCT_RETURN`, so incorrect inheritance from generic ELF headers is a real risk. The startup and dynamic-linker specs are also sensitive to platform evolution.

## Test/Build Signals
Cross-builds for static, dynamic, shared, and profiled binaries are the best signal. Compile-time checks against system header type expectations and debug-info register tests provide additional confidence.
