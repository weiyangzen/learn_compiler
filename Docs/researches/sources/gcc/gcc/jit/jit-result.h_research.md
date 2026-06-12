# Research: sources/gcc/gcc/jit/jit-result.h

## Purpose
This header declares the lightweight `gcc::jit::result` wrapper representing a loaded JIT compilation result. It defines the ownership boundary for the dynamic library handle and temporary-directory cleanup.

## Important APIs/data structures
- `class result : public log_user`.
- `typedef handle`: `HMODULE` on Windows, `void *` elsewhere.
- Constructor `result(logger *, handle, tempdir *)`.
- Destructor `~result()`.
- Lookup methods `get_code(const char *)` and `get_global(const char *)`.
- Private members `m_dso_handle` and `m_tempdir`.

## Control flow
The class is intentionally minimal: construction stores state, callers query symbols by name, and destruction releases the loaded module and any retained temporary directory. Actual control flow for those operations lives in `jit-result.cc`.

## Dependencies
- Requires `log_user` and `tempdir` definitions from surrounding JIT infrastructure, though the header relies on prior inclusion rather than including them directly here.
- Uses `<minwindef.h>` only on Windows for `HMODULE`.

## Integration points
- Returned from recording/playback compilation paths as the executable artifact boundary.
- Serves as the C++ internal backing for public `gcc_jit_result` operations.
- Couples directly to `jit-tempdir` because the result may extend tempdir lifetime past the playback context.

## Risks
- The header’s dependency assumptions are fragile; it relies on transitive inclusion for `log_user` and `tempdir`.
- No explicit copy/move restrictions are declared, so correctness depends on higher-level usage avoiding accidental copies of owning state.
- Raw symbol lookup returns `void *`, leaving type safety to callers.

## Test/build signals
- Tiny interface surface suggests tests are integration-based rather than unit-local.
- The platform-specific `handle` typedef makes this header part of cross-platform build coverage.
