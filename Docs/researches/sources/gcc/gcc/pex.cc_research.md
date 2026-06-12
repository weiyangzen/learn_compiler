# Research: sources/gcc/gcc/pex.cc

## Purpose

`pex.cc` provides a thin C++ convenience layer over libiberty’s `pex` process-execution API. Its main role is to adapt C-style argument and file-handling interfaces into RAII-friendly C++ wrappers used elsewhere in GCC.

## Important APIs and Data Structures

- `read_all_of_file(FILE *f_in)` is a local helper that reads an entire `FILE *` into `std::vector<char>`, returning `nullptr` on I/O failure.
- `file_wrapper::read_all()` delegates to `read_all_of_file(m_file)` and exposes whole-file reads on the wrapper type declared in `pex.h`.
- `pex::run(int flags, const char *executable, const std::vector<std::string> &args, const char *outname, const char *errname, int *err)` converts a `std::vector<std::string>` to a null-terminated `char *argv[]` and forwards to `pex_run`.

## Control Flow

The file is intentionally small. `read_all_of_file` repeatedly calls `fread` into a stack buffer, grows the destination vector geometrically with `reserve`, copies each chunk into the final buffer, and returns `nullptr` if the loop terminates for a reason other than EOF. `file_wrapper::read_all` simply applies this helper to the wrapped `FILE *`.

`pex::run` performs argument adaptation only: it collects mutable `char *` pointers to each argument string’s internal buffer, appends a terminating `nullptr`, and then calls the underlying libiberty `pex_run` using the already-owned `pex_obj`.

## Dependencies

- Includes `pex.h`, which in turn depends on libiberty `pex_*` APIs.
- Uses GCC utility headers (`config.h`, `system.h`, `coretypes.h`) primarily for environment consistency and `gcc_assert`.
- Uses standard library facilities enabled through `INCLUDE_STRING` and `INCLUDE_VECTOR`.

## Integration Points

- This file is the implementation companion to `pex.h` and is meant to be consumed by GCC code that prefers C++ RAII wrappers over raw `pex_obj *` and `FILE *`.
- It delegates all process creation semantics to libiberty; there is no GCC-specific spawning policy here beyond wrapping the interface.
- `file_wrapper::read_all` complements `pex::read_output()` from the header by making captured subprocess output easy to materialize in memory.

## Risks

- `pex::run` uses `const_cast<char *>` on `std::string::c_str()` pointers to satisfy the C API. This is safe only because `pex_run` is expected not to mutate the argument strings; if that contract changed, this wrapper would become unsafe.
- `read_all_of_file` returns `nullptr` on non-EOF termination but does not surface richer error detail, so callers only get success/failure rather than structured diagnostics.
- The implementation assumes the wrapped `FILE *` is valid and readable; there is no null-guard before `fread`.

## Test/Build Signals

- The code is straightforward and mostly validated by compilation and downstream use sites. The primary local runtime signals are:
  - `gcc_assert` on vector capacity expectations,
  - `nullptr` return for read failures,
  - successful subprocess execution through `pex_run`.
- Useful tests would cover:
  - argument forwarding with multiple arguments,
  - large output capture exceeding the initial 4 KB buffer,
  - I/O failure handling in `read_all`,
  - interaction with borrowed versus owned `FILE *` lifetimes managed in `pex.h`.
