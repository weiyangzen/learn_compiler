# Research: sources/gcc/gcc/config/i386/netbsd64.h

## Purpose
This header configures the x86-64 ELF target for NetBSD, including builtins, multilib linker selection, entry point naming, preprocessor specs, and profiling behavior.

## Important APIs/Data Structures
The key interfaces are `TARGET_OS_CPP_BUILTINS`, `SUBTARGET_EXTRA_SPECS`, `LINK_SPEC`, `NETBSD_ENTRY_POINT`, `CPP_SPEC`, `FUNCTION_PROFILER`, and `HAVE_ENABLE_EXECUTE_STACK`. `LINK_SPEC` is the main multilib-aware macro, selecting `elf_i386` or `elf_x86_64`.

## Control Flow
Driver expansion chooses linker emulation based on `-m32` or `-m64`. The profiling macro branches on `TARGET_64BIT` and `flag_pic`, though both PIC branches emit `call *__mcount@PLT`, while the non-PIC branch emits a direct `__mcount` call.

## Dependencies
It depends on NetBSD configuration macros such as `NETBSD_CPP_SPEC`, `NETBSD_LINK_SPEC_ELF`, and `NETBSD_OS_CPP_BUILTINS_ELF`. It also assumes the common x86 target macros like `TARGET_64BIT` are already established.

## Integration Points
This file is the NetBSD x86-64 OS overlay paired with the common i386/x86 multilib infrastructure. It influences both driver behavior and emitted profiling calls.

## Risks
Multilib routing and entry-point naming must match the target runtime precisely. Since the profiling macro is hand-written and architecture-sensitive, it is an easy place for subtle calling or relocation regressions.

## Test/Build Signals
Cross-build tests for `-m32` and `-m64` are the main signal, along with profiling code-generation checks under PIC and non-PIC modes. Startup tests on actual NetBSD runtimes validate the entry point and loader assumptions.
