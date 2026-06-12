# Research: sources/gcc/gcc/m2/mc-boot-ch/Gwrapc.c
## Purpose
This file provides assorted libc utility wrappers that did not fit cleanly into the narrower `Glibc.c` interface, especially filesystem metadata, user-account lookup, signbit queries, and a few constant fetches.

## Important APIs/Data Structures
Key exports are `wrapc_strtime`, `wrapc_filesize`, `wrapc_filemtime`, `wrapc_getrand`, `wrapc_getusername`, `wrapc_getnameuidgid`, `wrapc_signbit`, `wrapc_signbitl`, `wrapc_signbitf`, `wrapc_SeekSet`, `wrapc_SeekEnd`, `wrapc_ReadOnly`, and `wrapc_WriteOnly`, plus empty `_M2_wrapc_init/_fini`.

## Control Flow
Most wrappers call a single host API and normalize the result. `wrapc_strtime` truncates the `ctime` string in place at offset 24. `wrapc_filesize` uses `fstat` and splits `st_size` into low/high unsigned components. User lookup is conditional on `<pwd.h>` availability and returns fallback values when absent.

## Dependencies
It depends on `config.h`, `system.h`, `ansidecl.h`, `gm2-libs-host.h`, libc/POSIX file APIs, `stat`, time APIs, RNG, and optionally `<pwd.h>`.

## Integration Points
This is a catch-all support module for generated runtime code that needs host constants or metadata without importing large swaths of libc directly.

## Risks
`wrapc_getusername` dereferences `getpwuid(getuid())` without checking for `NULL`, so account lookup failure would crash. `wrapc_strtime` edits the buffer returned by `ctime`, which is shared static storage. `wrapc_getrand` uses `rand() % n`, so it inherits modulo bias and undefined behavior for `n <= 0`.

## Test/Build Signals
Feature-macro guards such as `HAVE_CTIME`, `HAVE_PWD_H`, `HAVE_SIGNBIT*` are the main build signals. There are no tests, and behavior varies materially by host configuration.
