# Research: sources/gcc/gcc/jit/jit-result.cc

## Purpose
This source implements `gcc::jit::result`, the runtime handle returned after successful JIT compilation. Its job is to own the loaded shared object/module and provide symbol lookup for compiled functions and globals.

## Important APIs/data structures
- `result::result(logger *, handle, tempdir *)`: stores the dynamic-library handle plus optional delayed-cleanup tempdir.
- `result::~result()`: unloads the module with `dlclose` or `FreeLibrary` and then deletes the tempdir if ownership was transferred.
- `void *get_code(const char *funcname)`: resolves compiled function symbols.
- `void *get_global(const char *name)`: resolves exported global symbols.
- `handle`: platform-specific alias from `jit-result.h` (`HMODULE` on Windows, `void *` elsewhere).

## Control flow
Construction is simple state capture. Destruction first unloads the loaded artifact, then performs deferred filesystem cleanup by deleting `m_tempdir`. Symbol lookup clears the prior platform error state, calls `GetProcAddress`/`dlsym`, then prints any lookup failure to `stderr` using either `print_last_error` or `dlerror`.

## Dependencies
- GCC/JIT infrastructure: `jit-common.h`, `jit-logging.h`, `jit-result.h`, `jit-tempdir.h`.
- Platform loader APIs: `dlfcn` through `system.h` on non-Windows, `GetProcAddress`/`FreeLibrary` on Windows.
- Windows support helper: `jit-w32.h`.

## Integration points
- Consumed by the public `gcc_jit_result_*` API layer after playback compilation finishes.
- Coordinates with `jit-tempdir` for delayed deletion of the temporary compilation directory and produced `fake.so`.
- Uses the shared logger infrastructure for scoped tracing.

## Risks
- Lookup errors are only printed, not surfaced as structured diagnostics, so callers can easily miss failure details.
- Ownership transfer of `tempdir` is implicit and raw-pointer-based.
- Unload happens before tempdir deletion; if platform-specific unloading leaves file locks or delayed cleanup behavior, cleanup could be inconsistent.

## Test/build signals
- Explicit `_WIN32` branching shows this unit is part of the portability boundary.
- The destructor comment references PR `jit/64206`, indicating a regression history around cleanup timing.
- This file has no compile logic of its own, so its correctness is mainly exercised by integration tests that compile code, fetch symbols, and release results.
