# Research: sources/gcc/libbacktrace/posix.c

## Purpose
Implements the minimal POSIX file open/close layer used by object readers in libbacktrace.

## Important APIs and Data Structures
- `backtrace_open` opens a file read-only, optionally reporting missing files through an out-parameter instead of an error callback.
- `backtrace_close` closes a descriptor and reports failures.
- The `does_not_exist` flag is part of the public internal contract for alternate debug-file probing.

## Control Flow
`backtrace_open` initializes the missing-file flag, opens with `O_RDONLY`, `O_BINARY`, and `O_CLOEXEC` when available, and treats `ENOENT` or `EACCES` as a soft-miss when the caller requested that behavior. It then applies `FD_CLOEXEC` via `fcntl` as a compatibility fallback. `backtrace_close` is a thin error-reporting wrapper around `close`.

## Dependencies
Uses standard POSIX file APIs from `<fcntl.h>`, `<sys/stat.h>`, and `<unistd.h>`. It depends on libbacktrace callback conventions but otherwise contains no format logic.

## Integration Points
Every format-specific initializer enters the file system through this layer, including the COFF and XCOFF loaders read in this work item. The soft-miss path is important when searching for companion debug artifacts.

## Risks
Treating `EACCES` as "does not exist" is intentional for some test environments but can hide genuine permission bugs. The API also assumes descriptors are the only state required by higher-level readers.

## Test/Build Signals
No file-local test exists, but virtually all integration tests for libbacktrace depend on successful descriptor handling. Build portability is signaled by the compatibility definitions for `O_BINARY`, `O_CLOEXEC`, and `FD_CLOEXEC`.
