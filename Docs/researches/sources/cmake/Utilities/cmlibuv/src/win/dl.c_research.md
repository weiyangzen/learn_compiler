# Research: sources/cmake/Utilities/cmlibuv/src/win/dl.c

## Purpose
Implements Windows dynamic-library loading for libuv, including UTF-8 to UTF-16 path conversion, symbol lookup, unload, and human-readable error reporting stored on `uv_lib_t`.

## Important APIs/data structures
- `uv_dlopen(const char* filename, uv_lib_t* lib)`: converts UTF-8 path to UTF-16 and loads the DLL with `LoadLibraryExW`.
- `uv_dlsym(uv_lib_t* lib, const char* name, void** ptr)`: resolves an exported symbol using `GetProcAddress`.
- `uv_dlclose(uv_lib_t* lib)`: frees stored error text and unloads the library.
- `uv_dlerror(const uv_lib_t* lib)`: returns the current stored error message or `"no error"`.
- Internal helpers: `uv__dlerror`, `uv__format_fallback_error`.
- `uv_lib_t` fields used here are `handle` and `errmsg`.

## Control flow
`uv_dlopen` clears previous state, converts the incoming UTF-8 filename with `uv_wtf8_length_as_utf16` and `uv_wtf8_to_utf16`, bounds-checks against a fixed 32768-wide buffer, and calls `LoadLibraryExW`. Any conversion or loading failure is routed through `uv__dlerror`, which refreshes `lib->errmsg` and returns `-1`.

`uv_dlsym` performs the symbol lookup and likewise normalizes success or failure through `uv__dlerror`. `uv_dlclose` is responsible for releasing both the error string allocated via `LocalFree` and the library handle via `FreeLibrary`.

The internal error helper first tries `FormatMessageA` with an English locale, then retries with the process default locale if multilingual resources are missing. For `ERROR_BAD_EXE_FORMAT`, it substitutes the failing filename into the message if the system string contains `%1`. If all formatting fails, it emits a generic `"error: %1!d!"` fallback.

## Dependencies
- Includes `uv.h` and `internal.h`.
- Windows APIs: `LoadLibraryExW`, `GetProcAddress`, `FreeLibrary`, `FormatMessageA`, `LocalFree`, language macros, and error codes.
- Internal UTF conversion helpers: `uv_wtf8_length_as_utf16`, `uv_wtf8_to_utf16`.

## Integration points
- Provides the Windows backend for public `uv_dlopen`/`uv_dlsym`/`uv_dlclose` APIs.
- Shares libuv error-convention behavior by storing per-library error strings rather than using `errno`.
- Depends on caller-managed `uv_lib_t` lifetime.

## Risks
- `uv_dlopen` uses a fixed-size stack buffer for UTF-16 paths; extremely long paths are rejected with `ERROR_INSUFFICIENT_BUFFER`.
- Error text ownership is manual and tied to `LocalFree`; callers that hold `uv_dlerror()` pointers across later operations may observe stale or freed messages.
- Symbol pointers are cast through `uintptr_t`, which is standard for Windows API usage but still a portability-sensitive idiom.

## Test/build signals
- Unicode path handling is a primary behavior worth testing because it exercises the non-ASCII conversion path.
- The special-case fallback for locale/resource lookup errors suggests tests on stripped-down Windows environments can expose formatting regressions.
