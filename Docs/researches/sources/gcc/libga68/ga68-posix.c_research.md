# Research: sources/gcc/libga68/ga68-posix.c

## Purpose
This file implements the POSIX-oriented runtime prelude for Algol 68 programs, wrapping file descriptors, environment access, process exit, socket connection, basic file metadata, and UTF-8/UTF-32 I/O conversion behind `libga68` entry points.

## Important APIs/Data Structures
Key APIs include `_libga68_posixfopen`, `_libga68_posixcreat`, `_libga68_posixclose`, `_libga68_posixfputs`, `_libga68_posixfputc`, `_libga68_posixfgetc`, `_libga68_posixfgets`, `_libga68_posixfconnect`, `_libga68_posixfsize`, `_libga68_posixlseek`, `_libga68_posixargc`, `_libga68_posixargv`, `_libga68_posixgetenv`, `_libga68_posixperror`, `_libga68_posixstrerror`, and `_libga68_posixexit`. Important state is the private `_libga68_errno`, global fd aliases for stdin/stdout/stderr, and the exported flag constants such as `_libga68_file_o_default`.

## Control Flow
Most wrappers convert UTF-32 strings to UTF-8, call a libc/POSIX primitive, cache `errno`, then convert results back as needed. Input routines are more involved: `_libga68_posixfgetc` reads one byte, infers the UTF-8 sequence length, pulls the remaining bytes, and validates via `_libga68_u8_mbtouc`; `_libga68_posixfgets` either reads a fixed character count or grows a buffer in chunks until newline or EOF. `_libga68_posixfconnect` creates a socket, resolves a hostname with `gethostbyname`, fills `sockaddr_in`, and closes on error.

## Dependencies
It depends heavily on `ga68-unistr.c` for Unicode conversions, on the allocation layer for buffers, and on POSIX headers such as `<fcntl.h>`, `<unistd.h>`, `<sys/socket.h>`, `<netdb.h>`, and `<sys/stat.h>`.

## Integration Points
`_libga68_posixargc` and `_libga68_posixargv` consume the globals initialized in `libga68.c`. Generated Algol 68 code uses these routines as its bridge to host process state, file I/O, and networking.

## Risks
The code uses `gethostbyname`, which is legacy and not thread-friendly. Error handling stores one process-global `_libga68_errno`, so concurrent calls would race. The variable-length input path reallocates in a non-obvious `n * 80 + 80` pattern, and `_libga68_posixargv`’s `n > _libga68_argc` check still indexes `argv[n - 1]`, so caller conventions must match the runtime’s 1-based expectation exactly.

## Test/Build Signals
Good build signals are successful compilation against POSIX headers and correct linkage of Unicode helpers. Useful runtime signals are round-trip UTF-8 I/O, correct `errno` propagation through `perror`/`strerror`, successful hostname connection, EOF handling via the pseudo-character `-1`, and correct behavior of `lseek`/`fsize` on regular files.
