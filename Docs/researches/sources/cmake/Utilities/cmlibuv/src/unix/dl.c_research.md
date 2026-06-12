# Research: sources/cmake/Utilities/cmlibuv/src/unix/dl.c

## Purpose
This file implements libuv’s Unix dynamic-library wrapper: open a shared object, resolve a symbol, close the library, and retrieve a stable error string.

## Important APIs/Data Structures
- Public APIs: `uv_dlopen()`, `uv_dlclose()`, `uv_dlsym()`, and `uv_dlerror()`.
- Internal helper `uv__dlerror()` captures the current `dlerror()` string into `uv_lib_t.errmsg`.
- `uv_lib_t` is defined by platform headers and holds the `dlopen()` handle plus cached error string.

## Control Flow
- `uv_dlopen()` clears any stale `dlerror()` state, resets `errmsg`, attempts `dlopen(..., RTLD_LAZY)`, and stores either the handle or the copied error string.
- `uv_dlsym()` clears `dlerror()`, resolves the symbol, and on failure refreshes the cached error string.
- `uv_dlclose()` frees the cached error string first, then closes the dynamic library handle if one is present.
- `uv_dlerror()` returns the cached message or `"no error"` if none is stored.

## Dependencies
- Internal headers: `uv.h`, `internal.h`.
- System headers: `dlfcn.h`, `errno.h`, `string.h`, `locale.h`.
- Memory helpers: `uv__strdup()` and `uv__free()`.

## Integration Points
- This file is the Unix implementation behind libuv’s public dynamic-loading API, corresponding to a different implementation on Windows.
- Callers rely on the cached error string remaining valid after the immediate `dlerror()` call site.

## Risks
- `dlerror()` is thread-local but transient; the wrapper must duplicate strings immediately, which this implementation does.
- `uv_dlopen()` uses `RTLD_LAZY` unconditionally; callers needing eager resolution cannot influence that here.

## Test/Build Signals
- The API is small and directly bound to POSIX `dl*` behavior.
- Error caching and cleanup are the main observable correctness points.
