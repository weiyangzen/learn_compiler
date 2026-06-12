# Research: sources/gcc/gcc/m2/pge-boot/Glibc.cc

## Purpose
This file provides a C-library wrapper surface for gm2 code. It exposes selected libc and syscall-like operations behind stable `libc_*` names and performs some light format-string preprocessing for the printf wrappers.

## Important APIs/Data Structures
Implemented exports include wrappers for `read`, `write`, `close`, `exit`, `perror`, `abort`, `strlen`, `printf`, `snprintf`, `malloc`, `free`, `strcpy`, `strncpy`, `unlink`, `system`, `memcpy`, `getenv`, `putenv`, `creat`, `open`, `lseek`, `realloc`, `memset`, `memmove`, `getpid`, `sleep`, and `atexit`. No persistent state is maintained.

## Control Flow
Most functions are direct one-line forwards to the corresponding host routine. `libc_printf` and `libc_snprintf` are the exceptions: they copy the provided format string into a local buffer while translating backslash escapes such as `\\n` into real characters, then call `vfprintf` or `vsnprintf`.

## Dependencies
The implementation includes `config.h` and `system.h`, then relies on the host libc for all actual behavior. The header declares many more functions than this file implements, so full integration depends on additional objects or inline linkage elsewhere.

## Integration Points
Higher-level runtime modules such as `SysStorage` call these wrappers instead of raw libc functions, making this file part of the portability and ABI boundary. The wrapper naming also keeps generated gm2 code from depending directly on host headers.

## Risks
Header/implementation mismatch is the largest visible issue: the header advertises many libc wrappers not implemented in this compilation unit. The printf preprocessors also manually rewrite the format string and may mishandle unexpected backslash sequences or rely on GNU `index`.

## Test/Build Signals
Tests should verify the implemented wrappers, especially the format-string translation behavior of `libc_printf` and `libc_snprintf`. Link-stage checks are essential because consumers may reference wrapper symbols declared in the header but absent from this file.
