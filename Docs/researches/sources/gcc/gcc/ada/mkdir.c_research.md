# Research: sources/gcc/gcc/ada/mkdir.c

## Purpose
`mkdir.c` implements the portable GNAT runtime wrapper `__gnat_mkdir`, hiding platform differences in directory creation signatures and pathname encoding.

## Important APIs/data structures
- Exported function `__gnat_mkdir(char *dir_name, int encoding)`.
- On MinGW, the function uses conversion macros from `mingw32.h` and the `Encoding_Unspecified` / `Encoding_UTF8` protocol from `adaint.h`.

## Control flow
The function is split by target:
- On VxWorks it casts the system `mkdir` symbol to a POSIX-like two-argument prototype and always supplies broad permissions.
- On MinGW it converts the incoming narrow string to `TCHAR[]` according to the requested encoding and calls `_tmkdir`.
- Elsewhere it directly calls POSIX `mkdir(dir_name, S_IRWXU | S_IRWXG | S_IRWXO)`.

## Dependencies
- Uses `runtime.h` in runtime builds or `config.h`/`system.h` in compiler-tool builds.
- Includes `adaint.h` for encoding constants and shared runtime declarations.
- On MinGW it depends on `mingw32.h` and `<windows.h>`.

## Integration points
- Serves as the C bridge for Ada filesystem support that wants one stable symbol regardless of host ABI.
- Reuses the same Windows encoding policy as the rest of the runtime.

## Risks
- The VxWorks cast relies on an ABI assumption about `mkdir`; if that assumption changes, the workaround becomes unsafe.
- The MinGW path buffer is bounded by `GNAT_MAX_PATH_LEN`, so overly long paths can truncate before `_tmkdir`.
- Broad `0777`-style permissions are normalized policy, not caller-selected behavior.

## Test/build signals
- Build signal is target-conditional compilation on POSIX, VxWorks, and MinGW.
- Runtime signals are creating directories with ASCII and UTF-8 names on Windows and verifying VxWorks builds against the expected `mkdir` prototype variant.
