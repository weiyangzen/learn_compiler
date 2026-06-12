# Research: sources/cmake/Modules/FindMPI/test_mpi.c

## Purpose

`test_mpi.c` is the primary C/CXX validation probe used by `FindMPI.cmake`. It checks that an MPI candidate configuration can compile and link, optionally reports the compile-time MPI standard version macros, and can also verify presence of the removed MPI-2 C++ bindings.

## Important APIs/data structures

- Includes `mpi.h`.
- Conditionally constructs a sentinel string `INFO:MPI-VER[x.y]` from `MPI_VERSION` and `MPI_SUBVERSION`.
- Calls either:
  - `MPI_Init` / `MPI_Finalize`, or
  - `MPI::MPI_Init` / `MPI::MPI_Finalize` when `TEST_MPI_MPICXX` is defined.
- Uses `puts` or `std::puts` for output.
- Key static data:
  - `static char const mpiver_str[]` containing an easily grep-able version marker.

## Control flow

1. If `MPI_VERSION` and `MPI_SUBVERSION` macros exist, emit a sentinel string to stdout.
2. If compiled in `TEST_MPI_MPICXX` mode, initialize/finalize through the MPI-2 C++ API.
3. Otherwise initialize/finalize through the standard C bindings.
4. Return success.

The program is intentionally minimal because the goal is configuration validation, not behavioral testing.

## Dependencies

- Requires MPI headers and libraries compatible with either C or C++ compilation.
- Its behavior changes based on compile definitions injected by `FindMPI.cmake`.
- Used by `_MPI_try_staged_settings` in `FindMPI.cmake`.

## Integration points

- `FindMPI.cmake` compiles this probe for:
  - ordinary C/CXX validation (`normal` mode),
  - MPICXX validation (`TEST_MPI_MPICXX` mode).
- The compiled binary is also scanned with `file(STRINGS)` to extract the embedded `INFO:MPI-VER[...]` marker and populate `MPI_<lang>_VERSION*`.

## Risks

- The embedded version marker only works if the macros exist; very old MPI implementations may not define them.
- The MPICXX path intentionally targets a deprecated/removed API, so success there is environment-specific and should not be treated as a general modern MPI requirement.
- This is only a smoke test; it does not validate runtime launcher behavior or multi-process execution.

## Test/build signals

- Successful compilation and linkage are the main discovery signal for `MPI_<lang>_WORKS`.
- Presence of the `INFO:MPI-VER[...]` marker enables version extraction without running the binary.
- Success in `TEST_MPI_MPICXX` mode sets `MPI_MPICXX_FOUND`.
