# Research: sources/ccache/unittest/main.cpp

## Purpose
This file provides the doctest-based entry point for ccache’s C++ unit tests and ensures they run inside an isolated temporary working directory.

## Important APIs/Data Structures
- `prepare_test(int argc, char** argv)` returns `tl::expected<int, std::error_code>` and is responsible for testdir setup, invoking doctest, and cleanup.
- `doctest::Context` is the underlying test framework runner.
- The function uses `util::filesystem` helpers such as `current_path`, `remove_all`, and `create_directories`.
- On Windows, `main` sets `_CCACHE_TEST=1`; on all platforms it unsets `GCC_COLORS`.

## Control Flow
`main` first rejects running from the repository top directory by checking for `README.md`. It then calls `prepare_test`, which snapshots the current directory, creates `testdir/<pid>`, changes into it, runs doctest with the provided command line, and either removes the directory on success or leaves it in place on failure while printing its location. `main` unwraps the `expected` result and prints a filesystem error if setup or cleanup failed.

## Dependencies
The file depends on ccache utility headers for environment, expected, filesystem, formatting, and path handling, plus doctest. On platforms with `<unistd.h>`, it uses `getpid()`.

## Integration Points
Every unit test translation unit compiled into the `unittest` executable runs under this entry point. The temporary directory policy complements the shell harness’s `testdir` discipline and keeps filesystem-sensitive tests isolated.

## Risks
If filesystem setup fails, the whole unit suite exits before running tests. The top-directory guard is useful but assumes `README.md` is a reliable marker. Leaving failed test data behind is good for debugging but can accumulate stale directories if failures are frequent.

## Test/Build Signals
This file is the runtime harness for the unit suite. Successful creation and cleanup of `testdir/<pid>` plus clean doctest execution are strong signals that the test environment is sane.
