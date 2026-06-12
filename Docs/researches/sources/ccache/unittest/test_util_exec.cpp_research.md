# Research: sources/ccache/unittest/test_util_exec.cpp

## Purpose
This file tests `util::exec_to_string`, the helper that runs a command and captures combined output.

## Important APIs/data structures
- `util::exec_to_string(util::Args)`.
- `util::Args` for argument construction.
- File-writing helpers to synthesize batch or shell scripts.

## Control flow
One subcase creates a platform-specific command that writes to both stdout and stderr and verifies that the result contains both streams in order. The other subcase executes a nonexistent command and checks that the returned error matches expected spawn-failure patterns for Windows or POSIX.

## Dependencies
The suite depends on `ccache/util/exec.hpp`, `ccache/util/file.hpp`, `ccache/util/string.hpp`, doctest, and `testutil.hpp`.

## Integration points
This helper is used by higher-level routines such as command-output hashing and likely other utility wrappers around compiler or tool invocations.

## Risks
The error-path assertions are intentionally tolerant on POSIX because different spawn implementations can produce slightly different failures. Even so, the suite depends on local process-execution semantics.

## Test/build signals
This single-case suite provides a focused signal that process execution still captures stderr/stdout and reports spawn failures coherently.
