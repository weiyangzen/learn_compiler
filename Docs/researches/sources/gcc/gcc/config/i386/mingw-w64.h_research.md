# Research: sources/gcc/gcc/config/i386/mingw-w64.h

## Purpose
This header configures GCC’s i386/x86_64 Windows target for the mingw-w64 runtime and GNU toolchain. It defines preprocessor flags, startup/runtime library selection, assembler mode, linker subsystem behavior, DLL entry points, multilib defaults, and Win32 library dependencies.

## Important APIs/Data Structures
The main interfaces are `CPP_SPEC`, `REAL_LIBGCC_SPEC`, `STARTFILE_SPEC`, `ASM_SPEC`, `LIB_SPEC`, `SPEC_32`, `SPEC_64`, `SUB_LINK_ENTRY32`, `SUB_LINK_ENTRY64`, `SUB_LINK_SPEC`, `SUB_LINK_ENTRY`, `MULTILIB_DEFAULTS`, `LINK_SPEC_LARGE_ADDR_AWARE`, `LINK_SPEC_DISABLE_DYNAMICBASE`, `LINK_SPEC`, and `TARGET_LIBC_HAS_FUNCTION`. These macros collectively drive the compiler driver and link pipeline for mingw-w64.

## Control Flow
The driver expands different spec fragments depending on options like `-m32`, `-m64`, `-shared`, `-mdll`, `-municode`, `-mthreads`, `-mwindows`, `-mconsole`, `-static`, profiling flags, and CRT selection flags. Preprocessor control also switches entry point spellings and multilib defaults based on `TARGET_64BIT_DEFAULT` and `USE_MINGW64_LEADING_UNDERSCORES`.

## Dependencies
This file depends on broader MinGW configuration macros such as `SPEC_PTHREAD1`, `SPEC_PTHREAD2`, `SHARED_LIBGCC_SPEC`, `MCFGTHREAD_SPEC`, and feature probes like `HAVE_LD_PE_DISABLE_DYNAMICBASE`. It also assumes GNU binutils PE/PE+ linker semantics.

## Integration Points
`mingw-w64.h` is the main OS/runtime overlay for GCC’s Windows GNU targets. It connects front-end predefined macros, multilib policy, runtime object selection, DLL/shared-library entry behavior, and the set of default Win32 system libraries.

## Risks
Spec strings here are dense and option-sensitive, so ordering mistakes can silently produce wrong libraries or incompatible linker modes. Entry-point selection, CRT macro defines, and dynamic-base handling are especially error-prone because they interact with both ABI and platform security settings.

## Test/Build Signals
Strong signals come from driver self-tests that inspect expanded link lines for `-m32`, `-m64`, DLL, console/windowed, Unicode, pthread, and alternate CRT cases. Real linking of executables and DLLs across multilib variants is the most important end-to-end validation.
