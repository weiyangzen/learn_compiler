# Research: sources/gcc/gcc/m2/mc-boot/Gerrno.h

## Purpose

`Gerrno.h` provides a minimal Modula-2-facing view of C `errno` for the bootstrap runtime. Instead of exposing the full system header, it hard-codes a few error constants and exports one accessor for reading the current errno value.

## Important APIs/data structures

- `#define errno_EINTR 4`
- `#define errno_ERANGE 34`
- `#define errno_EAGAIN 11`
  - These constants expose a narrow subset of POSIX errno values used elsewhere in the generated runtime.
- `int errno_geterrno(void)`
  - Public accessor used to read the current thread/process error state from C.

## Control flow

The file contains no runtime logic, but its intended usage is simple:

1. A wrapper such as `libc_getcwd`, numeric conversion, or file I/O fails.
2. Caller compares `errno_geterrno()` against the exported constants.
3. Higher-level Modula-2 code chooses retry, resize, or abort behavior.

## Dependencies

- Only the standard generated support headers: `config.h`, `system.h`, and `<stdbool.h>`.
- No direct `errno.h` inclusion appears here, so the companion implementation must bridge to the host C library.

## Integration points

- `GmcFileName`, `Glibc`, and numeric conversion helpers are likely consumers whenever bootstrap code needs host error reporting without importing raw system headers.
- The hard-coded `ERANGE` constant is especially relevant for APIs described in `Glibc.h`, such as `libc_getcwd`.

## Risks

- Hard-coded errno numbers assume the target ABI matches these values; that is portable on common Unix-like systems but not universally guaranteed.
- The interface exposes only three constants, so callers needing other errno codes must extend the wrapper rather than using this header directly.
- Thread-local errno behavior is hidden behind `errno_geterrno`; correctness depends entirely on the implementation.

## Test/build signals

- Successful compilation only checks for the presence of the accessor declaration.
- Runtime tests should intentionally trigger `EINTR`, `ERANGE`, and `EAGAIN` producing operations to verify that the wrapper and numeric constants match the host libc.
- Cross-platform bootstrap builds are the main signal for whether the hard-coded constants remain valid on supported targets.
