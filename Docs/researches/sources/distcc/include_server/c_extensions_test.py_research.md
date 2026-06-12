# Research: sources/distcc/include_server/c_extensions_test.py

## Purpose
This file is a standalone smoke test for the `distcc_pump_c_extensions` C extension. It validates that the module exposes its metadata and docstrings, that the RPC-style token readers/writers round-trip data correctly, and that the fast filesystem helpers can be invoked repeatedly.

## Important APIs/Data Structures
- `RunTest(random_filename)`: drives all assertions against the extension using one temporary file.
- `main()`: creates a unique test directory under `/tmp`, invokes `RunTest`, and cleans up.
- Extension entry points under test:
  - `RTokenString(fd, token)`
  - `RArgv(fd)`
  - `XArgv(fd, argv)`
  - `OsPathExists(path)`
  - `OsPathIsFile(path)`
  - `Realpath(path)`

## Control Flow
`main()` creates a temporary directory and a single test file path, then `RunTest()`:
1. Checks module-level and API docstrings.
2. Writes a handcrafted RPC payload and verifies `RTokenString` rejects a wrong token.
3. Rewinds and verifies `RArgv` parses the same payload into `['tomato', 'potatos']`.
4. Uses `XArgv` plus `RArgv` to test a write/read round trip for `['Darth Vader', 'Barney']`.
5. Runs tight timing loops over `OsPathExists`, `os.path.exists`, `Realpath`, and `os.path.realpath`, printing elapsed times instead of asserting on performance.
6. Prints a pass marker and returns; `main()` removes the temporary artifacts in a `finally` block.

## Dependencies
- Python stdlib: `os.path`, `random`, `sys`, `time`
- Native module: `distcc_pump_c_extensions`

## Integration Points
- Exercises the same extension module used by `cache_basics.py`, `compress_files.py`, and `include_server.py`.
- Validates the file-descriptor RPC helpers that the include server uses to communicate with distcc clients.

## Risks
- The test is environment-dependent: it writes under `/tmp` and assumes filesystem operations succeed.
- Performance output is observational only; regressions in speed would not fail the test.
- It calls `main()` at import time, so the file behaves like an executable script rather than a unittest module.

## Test/Build Signals
- Success signal is printed text ending with `c_extenstions_test passed`.
- Failure modes are raw assertions, `SystemExit`, or extension-specific exceptions.
- The test implicitly requires the extension module to already be built and importable on `PYTHONPATH`.
