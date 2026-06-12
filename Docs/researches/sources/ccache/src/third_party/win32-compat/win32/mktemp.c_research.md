# Research: sources/ccache/src/third_party/win32-compat/win32/mktemp.c

## Purpose
This file provides BSD-style temporary name/file/directory creation on Windows, adapted from OpenBSD `mktemp.c`, including ccache-specific testing hooks and Windows errno normalization.

## Important APIs/Data Structures
- Public entry points are `bsd_mktemp`, `bsd_mkostemps`, `bsd_mkstemp`, `bsd_mkostemp`, `bsd_mkstemps`, and `bsd_mkdtemp`.
- `mktemp_internal` centralizes template validation, random name generation, retry logic, and mode-specific file or directory creation.
- Windows helpers `GetLastNtStatus` and `normalize_msvcrt_errno` translate some misleading CRT `EACCES` cases into `EEXIST`.
- `bsd_mkstemp_set_random_source` injects a deterministic random source for tests by overriding `arc4random_buf`.
- Constants such as `TEMPCHARS`, `MIN_X`, `MKTEMP_FILE`, and `MKOTEMP_FLAGS` define generation and flag constraints.

## Control Flow
`mktemp_internal` validates that the path contains at least six trailing `X` characters before any preserved suffix. It rejects unsupported open flags, then loops up to `INT_MAX` times, filling the `X` region with pseudo-random alphanumeric characters in chunks and attempting either an existence check, exclusive file creation, or directory creation. On Windows, wrapped `open`, `mkdir`, and `lstat` calls normalize certain CRT errno mappings before the retry logic decides whether to continue or fail.

## Dependencies
The file depends on standard C/POSIX headers plus Windows APIs under `_WIN32`, including `windows.h`, `ntstatus.h`, and `ntsecapi.h`. It also relies on CRT globals like `_doserrno` and optional test injection through `bsd_mkstemp_set_random_source`.

## Integration Points
This implementation is compiled into the `win32_compat` library and exposed through `mktemp.h`. The Windows-only unit test `sources/ccache/unittest/test_bsdmkstemp.cpp` explicitly targets the random-source hook and the errno-normalization behavior for existing files, directories, pending-delete files, and ACL failures.

## Risks
Temporary-file code is security-sensitive. Although the implementation uses exclusive creation and strong randomness, mistakes in template validation or flag handling would be high impact. The Windows errno remapping depends on internal NT status probing and old-toolchain workarounds, which can be brittle across runtimes. The file also contains several macro redefinitions of `open`, `mkdir`, and `lstat`, so local edits must be careful.

## Test/Build Signals
There is an explicit build/test signal from `unittest/CMakeLists.txt`, which adds `test_bsdmkstemp.cpp` on `WIN32`. That test verifies deterministic name generation, collision retries, directory collisions, pending-delete handling, and permission-denied cases, making this one of the better covered compatibility shims in the listed set.
