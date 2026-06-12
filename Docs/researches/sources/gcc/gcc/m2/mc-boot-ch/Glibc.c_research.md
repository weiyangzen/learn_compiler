# Research: sources/gcc/gcc/m2/mc-boot-ch/Glibc.c
## Purpose
This file centralizes low-level libc access behind a C ABI that generated Modula-2 code can call uniformly.

## Important APIs/Data Structures
The exported wrapper set includes file I/O (`libc_read`, `libc_write`, `libc_close`, `libc_open`, `libc_creat`, `libc_lseek`, `libc_unlink`), process/runtime calls (`libc_exit`, `libc_abort`, `libc_system`, `libc_getpid`, `libc_sleep`, `libc_atexit`), memory/string helpers (`libc_malloc`, `libc_free`, `libc_realloc`, `libc_memcpy`, `libc_memmove`, `libc_memset`, `libc_strlen`, `libc_strcpy`, `libc_strncpy`), time/environment helpers (`libc_time`, `libc_localtime`, `libc_getenv`, `libc_putenv`), and formatted output (`libc_printf`, `libc_snprintf`, `libc_perror`). Internal helpers implement optional tracing.

## Control Flow
Most functions are one-line pass-through wrappers. `libc_printf` and `libc_snprintf` first rewrite backslash escapes in Modula-2-provided format strings into real characters, then forward to `vfprintf`/`vsnprintf`. If `BUILD_MC_LIBC_TRACE` were enabled, `tracedb*` helpers would log selected operations and results.

## Dependencies
It depends on `config.h`, `system.h`, libc/POSIX facilities, variadic argument handling, and the host file/process APIs. The trace path also uses `getenv`, `strerror`, and `fflush`.

## Integration Points
Many generated modules in this subset rely on these wrappers indirectly, especially `GEnvironment.cc` and `GDynamicStrings.cc`. The C ABI avoids exposing C++ details to generated Modula-2 output.

## Risks
The dormant trace code appears stale: the `libc_lseek` trace format uses `%s` and `%p` for integer arguments, so enabling tracing could itself break diagnostics. `libc_exit` and `libc_abort` are declared as returning `int` but never return. `libc_putenv` preserves the host `putenv` ownership semantics, which is dangerous for callers that pass transient buffers.

## Test/Build Signals
The file is strongly build-driven: `EXTERN` changes with C vs C++, and tracing is compile-time gated by `BUILD_MC_LIBC_TRACE`. There are no unit tests; correctness is inferred from successful linking against host libc/POSIX.
