# Research: sources/ccache/test/fake-compilers/clang-march-native.sh

## Purpose
This shell script is a fake Clang compiler used by tests that exercise ccache’s handling of `-march=native` and compiler self-probing behavior.

## Important APIs/Data Structures
- The script inspects `$1` to distinguish probe mode (`-###`), preprocessing mode (`-E`), and compilation mode.
- In probe mode it prints a synthetic Clang diagnostic transcript to stderr, including a `-target-cpu` fragment populated from `$CC1_ARGS`.
- It writes either `preprocessed` or `compiled` to the output file inferred from the second-to-last argument.

## Control Flow
If invoked with `-###`, the script emits mock driver output and prints `bin/cc1` to stdout, simulating Clang’s internal compiler discovery. If invoked with `-E`, it writes a marker string to the expected output file. Otherwise it writes a compiled marker. The tests can then assert how ccache interpreted the probe output without invoking a real compiler backend.

## Dependencies
The script depends only on Bash built-ins and environment variable `CC1_ARGS`. It assumes callers pass arguments in the same position pattern that the tests expect.

## Integration Points
The `test/run` harness and specific suite scripts can point `CC` or related compiler variables at this script to emulate Clang. It is part of the broader fake-compiler fixture set used to verify compiler-detection and argument-hashing logic.

## Risks
The script is intentionally minimal and position-dependent, so changes in how tests invoke compilers can silently invalidate it. Because it only emulates a tiny subset of Clang behavior, it is useful only for narrow scenarios like `-###` parsing and output-file creation.

## Test/Build Signals
Its existence is a test signal rather than a build input. Suites related to argument processing or native-architecture probing rely on this fixture to reproduce deterministic compiler transcripts.
