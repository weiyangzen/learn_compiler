# Research: sources/gcc/gcc/ada/cstreams.c

## Purpose
Supplies the C-side primitives for `Interfaces.C.Streams`, exposing stdio status, stream constants, path canonicalization, 64-bit seek/tell helpers, and FIFO detection in a form Ada can import portably.

## Important APIs/Data Structures
- Status wrappers: `__gnat_feof`, `__gnat_ferror`, `__gnat_fileno`.
- Constant exports: `__gnat_constant_eof`, `_iofbf`, `_iolbf`, `_ionbf`, `l_tmpnam`, `seek_*`, and stream accessors `__gnat_constant_stdin/stdout/stderr`.
- Filesystem helpers: `char *__gnat_full_name(char *nam, char *buffer)`, `int __gnat_is_fifo(const char *path)`.
- Large-file helpers: `__gnat_ftell64`, `__gnat_fseek64`.
- No custom structs; logic relies on libc and OS path conventions.

## Control Flow
- Most functions are trivial wrappers.
- `__gnat_full_name` is a compile-time dispatch tree with distinct implementations for RTSS, MinGW, BSDs, VxWorks, and generic Unix-like systems.
- `__gnat_fseek64`/`__gnat_ftell64` choose `_fseeki64`, `fseeko`/`ftello`, or legacy `fseek`/`ftell` based on platform and reject offsets that do not fit `off_t`.
- `__gnat_is_fifo` performs `stat` and checks `S_ISFIFO` when available.

## Dependencies
- `stdio.h`, `sys/types.h`, `sys/stat.h`, `unistd.h`, `stdlib.h`, optionally `sys/mman.h`.
- `adaint.h` for GNAT path/runtime helpers and max path length.
- Platform macros for Windows, BSDs, Apple, Linux, RTSS, VxWorks, and AIX.

## Integration Points
- Direct support layer for Ada `Interfaces.C.Streams`.
- Shares portability responsibilities with `aux-io.c` and other runtime bridge files.
- Full-path logic depends on runtime services such as `__gnat_get_current_dir` and `__gnat_is_absolute_path`.

## Risks
- Path semantics differ materially by platform; bugs here surface as file lookup failures or malformed paths.
- Large-file behavior depends on correct `_FILE_OFFSET_BITS`, libc support, and lossless `off_t` conversion.
- Global exported constants mirror libc macros, so target header changes can alter Ada-visible behavior.

## Test/Build Signals
- Compiles as runtime support code; no embedded tests.
- Strongest signals are successful cross-platform builds and runtime tests covering path expansion, large-file seeks, and FIFO detection.
