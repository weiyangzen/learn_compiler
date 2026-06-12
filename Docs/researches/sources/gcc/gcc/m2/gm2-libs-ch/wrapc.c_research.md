# Research: sources/gcc/gcc/m2/gm2-libs-ch/wrapc.c

## Purpose
Collects miscellaneous libc wrappers needed by the Modula-2 runtime, especially file, user, and floating-point helpers.

## Important APIs/Data Structures
- Filesystem/user helpers: `wrapc_filesize`, `wrapc_filemtime`, `wrapc_fileinode`, `wrapc_getusername`, and `wrapc_getnameuidgid`.
- Floating-point helpers: `wrapc_signbit*`, `wrapc_isfinite*`, and `wrapc_isnan*`.
- Constant/value wrappers: `wrapc_strtime`, `wrapc_getrand`, `wrapc_SeekSet`, `wrapc_SeekEnd`, `wrapc_ReadOnly`, and `wrapc_WriteOnly`.

## Control Flow
The file is a grab bag of thin wrappers. Most functions forward directly to libc or POSIX (`ctime`, `fstat`, `getpwuid`, `isnan`, `fpclassify`, `rand`, constants like `SEEK_SET`), with small result-massaging logic such as splitting wide values into low/high words for Modula-2 callers.

## Dependencies
Direct textual dependencies come from: config.h, system.h, ansidecl.h, math.h, gm2-libs-host.h, pwd.h.

## Integration Points
The file lives in `gm2-libs-ch`, the C helper layer that backs higher-level Modula-2 library modules through exported C entry points and registration hooks. Higher-level Modula-2 modules call into these wrappers through generated foreign-function bindings or hand-written definition modules.

## Risks
Many wrappers expose raw host semantics directly, including possible `NULL`/`-1` returns and platform-specific field widths. Random-number and username helpers are especially thin and inherit libc limitations.

## Test/Build Signals
Build signals include successful compilation of the wrapper plus correct registration or initialization through runtime hook symbols such as _M2_wrapc_init, _M2_wrapc_finish. There are no file-local tests; validation comes from library/runtime integration tests and from exercising the wrapped host functionality.
