# Research: sources/cmake/Modules/FindMPI/libver_mpi.c

## Purpose

`libver_mpi.c` is a tiny MPI probe program used by `FindMPI.cmake` to discover the implementation-defined library/runtime version string returned by `MPI_Get_library_version`. It exists solely to be compiled and run during CMake detection, not as part of the project runtime.

## Important APIs/data structures

- Includes `mpi.h`.
- Uses `MPI_MAX_LIBRARY_VERSION_STRING` to size a stack buffer.
- Calls `MPI_Get_library_version(char*, int*)`.
- Uses `puts` or `std::puts` depending on whether the probe is compiled as C or C++.
- Key local data:
  - `char mpilibver_str[MPI_MAX_LIBRARY_VERSION_STRING]`
  - `int mpilibver_len`

## Control flow

The program is linear:

1. Allocate a fixed-size version string buffer.
2. Call `MPI_Get_library_version` to fill the buffer and output length.
3. Print the returned string to stdout.
4. Exit with status 0.

It deliberately does not call `MPI_Init` or `MPI_Finalize`, so the probe is only testing the library-version API surface.

## Dependencies

- Requires a valid MPI header and linkable MPI runtime exposing `MPI_Get_library_version`.
- Depends on standard C or C++ stdio for output.
- Invoked indirectly by `FindMPI.cmake` via `_MPI_try_staged_settings(... libver_mpi ... RUN_BINARY TRUE)`.

## Integration points

- `FindMPI.cmake` captures this program's stdout and stores it as `MPI_<lang>_LIBRARY_VERSION_STRING` when `MPI_DETERMINE_LIBRARY_VERSION` is enabled.
- The same source is reused for both C and CXX probes by renaming the source extension in the caller.

## Risks

- Because the output string is implementation-defined, downstream parsing cannot assume a stable format across MPI vendors.
- Running the binary is impossible or unreliable under cross-compilation and locked-down build environments.
- The lack of `MPI_Init` means this assumes `MPI_Get_library_version` is callable pre-initialization, which is typical but still depends on implementation behavior.

## Test/build signals

- A successful `try_run` indicates the header, link line, runtime launcher assumptions, and symbol resolution were all sufficient for this minimal probe.
- CMake treats nonzero exit or failed execution as inability to determine library version and falls back to `NOTFOUND`.
- The only machine-readable build signal is the emitted stdout string.
