# Research: sources/gcc/gcc/config/microblaze/linux.h

## Purpose
This header specializes the MicroBlaze target for Linux. It enables PIC support, sets Linux-specific preprocessor options and dynamic linker paths, configures TLS/GOT expectations, rewrites the link spec for shared/static builds and endianness, and arranges for executable-stack marking at asm file end.

## Important APIs/Data Structures
Key macros:
- `TARGET_SUPPORTS_PIC 1`
- `CPP_SPEC` adds `_POSIX_SOURCE` for `-posix` and `_REENTRANT` for `-pthread`
- `TLS_NEEDS_GOT 1`
- dynamic linker constants for glibc, uClibc, and musl, with musl endianness suffix logic through `MUSL_DYNAMIC_LINKER_E`
- `SUBTARGET_EXTRA_SPECS` supplies `dynamic_linker`
- `LINK_SPEC` handles `-shared`, `-static`, `-rdynamic`, selected dynamic linker, and `-EB`/`-EL`
- `TARGET_OS_CPP_BUILTINS()` delegates to `GNU_USER_TARGET_OS_CPP_BUILTINS()`
- `TARGET_ASM_FILE_END file_end_indicate_exec_stack`

There are no local structs or functions.

## Control Flow
This file participates in driver-time configuration:
1. GCC driver evaluates `LINK_SPEC` and `SUBTARGET_EXTRA_SPECS` while building the linker command.
2. Preprocessor setup runs `TARGET_OS_CPP_BUILTINS`.
3. Asm-file finalization calls `file_end_indicate_exec_stack`.

## Dependencies
Visible dependencies are:
- `GNU_USER_DYNAMIC_LINKER`
- `GNU_USER_TARGET_OS_CPP_BUILTINS()`
- `TARGET_BIG_ENDIAN_DEFAULT`
- `file_end_indicate_exec_stack`

Within the subset, `microblaze.cc` and `microblaze-c.cc` supply the deeper MicroBlaze backend and builtin behavior this Linux layer sits on top of.

## Integration Points
- Linux runtime linker selection for glibc/uClibc/musl
- PIC/TLS handling, which lines up with GOT logic implemented in `microblaze.cc`
- asm finalization for executable-stack notes
- driver-visible endianness coordination with the base MicroBlaze port

## Risks
- Dynamic linker paths are hard-coded strings and must match deployed filesystem layouts.
- `TLS_NEEDS_GOT 1` forces GOT-centric TLS assumptions; backend and runtime changes must stay aligned.
- The musl endianness suffix logic depends on the compile-time default and user endianness flags being consistent.
- `TARGET_SUPPORTS_PIC` advertises PIC support globally, so if deeper backend code regresses, failures will happen after option acceptance.

## Test/Build Signals
- Linux target links should show the expected `-dynamic-linker` path and `-EB`/`-EL` switches.
- `-pthread` and `-posix` preprocess output should define `_REENTRANT` and `_POSIX_SOURCE`.
- PIC/TLS builds should proceed without the option rejection path seen in `microblaze_option_override`.
- Assembler output should include executable-stack metadata through the file-end hook.
