# Research: sources/gcc/libgcc/config/vms/vms-ucrt0.c

## Purpose
This file implements a VMS crt0-style startup shim that presents a Unix-like `main(argc, argv, envp)` interface and maps the result back into VMS condition-code conventions.

## Important APIs/Data Structures
The main exported symbol is `__main`, optionally renamed to `ELF$TFRADR` on IA-64 via `MAIN_ASM_NAME`. It depends on VMS runtime entry `decc$main`, the user `main`, `_malloc32` for pointer-array allocation, the flag symbol `__gcc_main_flags`, and status constants such as `C$_EXIT1`, `SS$_NORMAL`, `STS$V_MSG_NO`, and `STS$M_INHIB_MSG`.

## Control Flow
Compilation is blocked unless `__INITIAL_POINTER_SIZE == 64`, which makes the pointer-conversion model explicit. At runtime `__main` asks `decc$main` to decode command-line state into `argc`, `argv`, and `envp`; if `MAIN_FLAG_64BIT` is set, it allocates 64-bit pointer arrays and widens the 32-bit pointer values manually, otherwise it reuses the original arrays directly.

After calling the user's `main`, the function optionally applies POSIX exit semantics when `MAIN_FLAG_POSIX` is set: it truncates the status to `0..255`, maps nonzero results onto VMS condition values relative to `C$_EXIT1`, upgrades `exit(1)` into a severe error, and suppresses the default runtime message for that exact case. A zero POSIX exit becomes `SS$_NORMAL`.

## Dependencies
This file depends on the VMS C runtime, mixed-width pointer conventions, and the special meaning of the address of `__gcc_main_flags` as a bitfield carrier. It also assumes `_malloc32` returns storage suitable for arrays of widened pointers.

## Integration Points
It is a startup object that runs before user code on VMS Unix-style builds. The file bridges GCC-generated `main` code, VMS process startup, and VMS status reporting rules, so it sits at the boundary between the target runtime and portable application code.

## Risks
The code performs aggressive casting between `int`, `__int64`, and pointer types, so it is sensitive to ABI changes and allocation assumptions. It also does not check `_malloc32` failures, meaning low-memory startup problems would degrade badly.

## Test/Build Signals
The compile-time pointer-size `#error` is a strong build signal. Runtime validation would come from VMS startup tests that cover 32-bit vs 64-bit argv handling and POSIX vs native exit-status mapping.
