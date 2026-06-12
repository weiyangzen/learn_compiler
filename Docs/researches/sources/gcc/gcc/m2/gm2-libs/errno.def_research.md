# Research: sources/gcc/gcc/m2/gm2-libs/errno.def

## Purpose
Provides a minimal Modula-2 view of C `errno` for runtime and library code that needs to inspect recent system-call failures.

## Important APIs/Data Structures
Exports three constants, `EINTR`, `ERANGE`, and `EAGAIN`, plus `geterrno() : INTEGER`. There are no complex data structures.

## Control Flow
The definition module has no control flow. Callers invoke `geterrno` after a failing foreign call and compare against the exported numeric constants.

## Dependencies
Depends on a C-side implementation of `geterrno` and assumes the host uses the conventional numeric values encoded here.

## Integration Points
Used by wrapper modules around libc, sockets, I/O, or conversion routines that need retry logic or range-error reporting in Modula-2 code.

## Risks
Hard-coding errno numbers is only safe if the supported targets match those values; portability to unusual libc/OS combinations is limited. The tiny constant set also means callers must reach elsewhere for most errno cases.

## Test/Build Signals
Build signal is successful resolution of `geterrno`. Runtime validation should force known `EINTR`, `ERANGE`, and `EAGAIN` cases and confirm the returned integer matches expectations on the target host.
