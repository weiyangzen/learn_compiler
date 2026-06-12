# Research: sources/gcc/gcc/config/i386/linux-common.h

## Purpose
This header centralizes Linux and Android common driver-spec behavior for the i386/x86 target family. It defines shared preprocessor, compiler, linker, library, startfile, endfile, and assembly-file-end hooks.

## Important APIs/Data Structures
The core interfaces are `TARGET_OS_CPP_BUILTINS`, `CC1_SPEC`, `LINK_SPEC`, `LIB_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `MPX_LD_AS_NEEDED_GUARD_PUSH`, `MPX_LD_AS_NEEDED_GUARD_POP`, and `TARGET_ASM_FILE_END`. `file_end_indicate_exec_stack_and_gnu_property` is the key external hook used at assembly finalization.

## Control Flow
Most control flow is delegated to `LINUX_OR_ANDROID_CC` and `LINUX_OR_ANDROID_LD`, which choose between GNU-user and Android variants when driver specs are expanded. At the end of assembly emission, `TARGET_ASM_FILE_END` routes through a helper that emits executable-stack and GNU property notes.

## Dependencies
This file depends on shared GNU-user and Android spec macros such as `GNU_USER_TARGET_LINK_SPEC`, `ANDROID_LINK_SPEC`, and `ANDROID_TARGET_OS_CPP_BUILTINS`. It also depends on linker capability detection like `HAVE_LD_PUSHPOPSTATE_SUPPORT`.

## Integration Points
Other Linux-family subtarget headers provide ABI-specific constants like loader paths, while this file provides the shared composition logic. It sits between generic x86 backend code and per-OS constant headers such as `linux.h` and `linux64.h`.

## Risks
Driver spec strings are fragile because small quoting or ordering errors can affect every Linux or Android build. The file-end hook is also security-relevant because it influences executable-stack notes and GNU property emission.

## Test/Build Signals
Signals include successful Linux and Android driver self-tests, startup-file selection tests, and assembly-output tests that inspect GNU property and executable-stack markers. Link-spec expansion tests are especially valuable here.
