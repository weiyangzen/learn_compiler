# Research: sources/flex/tests/testwrapper-direct.sh

## Purpose
This wrapper runs specialized Flex tests that care about the current working directory and expect a filename argument rather than stdin redirection. It normalizes how such tests are launched from generated build and test rules.

## Important APIs/Data Structures
The script uses `getopts`, `basename`, `cd`, and two configurable variables: `BINARY_DIR` and `SOURCE_DIR`. The derived `INPUT_NAME` comes from the test executable stem plus `.txt`.

## Control Flow
The wrapper enables strict shell mode, parses optional binary and source directory overrides, computes the expected input filename from the executable name, changes into the source directory, and executes the test binary from the binary directory while passing the input filename as argv.

## Dependencies
It depends on a POSIX shell, working `basename`, the presence of a same-stem `.txt` file in the source directory, and a test program that accepts the input file path as its first argument.

## Integration Points
This script is the natural launcher for tests such as `rescan_*.direct.*` whose `main()` functions open a named file. It complements `testwrapper.sh`, which handles stdin redirection and more general cases.

## Risks
It assumes a simple same-stem input naming scheme and a single text argument. Tests that need multiple inputs or table files would need other wrapper logic.

## Test/Build Signals
The wrapper itself emits shell tracing because of `set -euvx`. A successful signal is simply that the child test runs to completion from the source directory with the expected argv.
