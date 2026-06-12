# Research: sources/gcc/gcc/config/ia64/linux.h

## Purpose
This file specializes the generic IA-64 target for GNU/Linux. It adjusts driver specs, startup/end files, linker defaults, OS predefines, soft-fp libfunc initialization, and a few runtime constants to match the Linux ABI and toolchain layout.

## Important APIs/Data Structures
The key interfaces are macro overrides: `TARGET_OS_CPP_BUILTINS`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LINK_SPEC`, `CPP_SPEC`, `JMP_BUF_SIZE`, `LINK_EH_SPEC`, `TARGET_INIT_LIBFUNCS`, and `STACK_CHECK_STATIC_BUILTIN`. `GLIBC_DYNAMIC_LINKER` provides the Linux IA-64 dynamic loader path used by link specs.

## Control Flow
Configuration flow is entirely spec-driven. GCC uses `CC1_SPEC` and CPP builtins during compilation startup, then link and startup-file selection resolves through `STARTFILE_SPEC`/`ENDFILE_SPEC` depending on `shared`, `pie`, `profile`, and fast-math options, while EH and soft-fp initialization are redirected to Linux-specific helpers.

## Dependencies
It depends on generic IA-64 definitions and on generic Linux user-space helpers such as `GNU_USER_TARGET_OS_CPP_BUILTINS` and `GNU_USER_DYNAMIC_LINKER`. The `HAVE_LD_PIE` conditional ties behavior to linker capability detection from configure-time machinery.

## Integration Points
This header sits between `ia64.h` and higher-level Linux config headers. It influences preprocessing macros seen by user code, startup object selection in the driver, dynamic-linker choice, libgcc EH linkage policy, and the backend’s soft-float helper initialization.

## Risks
Incorrect spec strings here can produce link-time failures or subtly wrong startup behavior, especially around `pie`, profiling, and `crtfastmath.o`. The explicit empty `LINK_EH_SPEC` is also sensitive because it relies on IA-64’s EH runtime arrangement rather than generic Linux defaults.

## Test/Build Signals
Signals include successful driver self-tests for `-shared`, `-pie`, `-pg`, and `-ffast-math`, correct dynamic linker selection in emitted link lines, and runtime validation that startup objects and unwind support remain correct on IA-64 Linux targets.
