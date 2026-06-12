# Research: sources/gcc/gcc/m2/pge-boot/Gwrapc.cc

## Purpose
Implements a small portability layer that exposes selected libc, filesystem, user-account, math-sign, and constant-query helpers to GNU Modula-2 bootstrap code.

## Important APIs/data structures
- Time/filesystem helpers: `wrapc_strtime`, `wrapc_filesize`, `wrapc_filemtime`.
- Random/user helpers: `wrapc_getrand`, `wrapc_getusername`, `wrapc_getnameuidgid`.
- Numeric sign helpers: `wrapc_signbit`, `wrapc_signbitf`, `wrapc_signbitl`.
- Constant queries: `wrapc_SeekSet`, `wrapc_SeekEnd`, `wrapc_ReadOnly`, `wrapc_WriteOnly`.
- Module hooks: `_M2_wrapc_init`, `_M2_wrapc_finish`.

## Control flow
- Most wrappers directly forward to a host call and normalize the result.
- Feature availability is compile-time gated with `#if defined(HAVE_CTIME)`, `HAVE_PWD_H`, and `HAVE_SIGNBIT*`.
- User lookup functions fall back to `"unknown"` or `-1` uid/gid when password-database support is unavailable.
- Lifecycle hooks are empty.

## Dependencies
- Includes `config.h`, `system.h`, `ansidecl.h`, and `gm2-libs-host.h`.
- Uses host APIs such as `ctime`, `fstat`, `rand`, `getpwuid`, `getpwnam`, `signbit`, and file/open constants.

## Integration points
- `Gwrapc.h` exposes the declarations consumed by Modula-2 bootstrap/runtime code.
- The functions abstract host-specific constants and optional libc APIs away from Modula-2 sources.

## Risks
- `wrapc_getrand` performs `rand() % n` without guarding `n <= 0`.
- `wrapc_getusername` dereferences `getpwuid(getuid())` without a null check when `pwd.h` is available.
- Header/implementation drift is visible here: some declarations in `Gwrapc.h` are not implemented in this file.

## Test/build signals
- Primary signal is successful compilation across hosts with different feature macros.
- Runtime behavior depends heavily on configure probes and libc availability rather than internal tests.
