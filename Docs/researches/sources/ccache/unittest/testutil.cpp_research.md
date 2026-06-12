# Research: sources/ccache/unittest/testutil.cpp

## Purpose
This file implements `TestUtil::TestContext`, the fixture object used by many unit tests to isolate filesystem side effects in per-test subdirectories.

## Important APIs/data structures
- `TestUtil::TestContext` constructor and destructor.
- Static counter `TestContext::m_subdir_counter`.
- `util::value_or_throw` and `util::throw_on_error` wrapping filesystem operations.
- `core::Error` for hard failures when the test context is invalid.

## Control flow
On construction, `TestContext` records the current path, verifies that its parent directory is named `testdir`, increments a global counter, creates a unique `test_<n>` subdirectory, and switches the process cwd into that subdirectory. On destruction, it switches cwd back to the original test directory without attempting cleanup.

## Dependencies
The file depends on `testutil.hpp`, `ccache/core/exceptions.hpp`, `ccache/util/expected.hpp`, `ccache/util/filesystem.hpp`, and `ccache/util/format.hpp`.

## Integration points
Almost every filesystem-touching unit test in this subset instantiates `TestContext`. It is the main isolation mechanism that keeps test fixtures from colliding via cwd-relative paths.

## Risks
The helper assumes tests run from a directory whose parent is literally named `testdir`; invoking it elsewhere throws. The static counter is process-global and not reset, so parallel test-process semantics would matter if this fixture were reused differently.

## Test/build signals
There are no direct doctest cases here, but the correctness of many other suites depends on this file’s cwd-switching behavior.
