# Research: sources/ccache/test/fake-compilers/gcc-march-native-win.sh

## Purpose
This fake GCC script simulates Windows-style GCC driver output for tests around `-march=native` handling and cc1 probing.

## Important APIs/Data Structures
- It branches on the first argument exactly like the other fake compiler fixtures.
- In `-###` mode it emits a mock GCC transcript containing a Windows path `"/example/cc1.exe" -E -quiet $CC1_ARGS`.
- It writes `preprocessed` or `compiled` into the output file path inferred from the argument list.

## Control Flow
The script prints fake built-in specs and `COLLECT_GCC_OPTIONS` output when called with `-###`, then echoes `bin/cc1`. In preprocessing mode it writes a marker to the destination file. In all other cases it simulates compilation by writing `compiled`.

## Dependencies
It depends on Bash and the caller-provided `CC1_ARGS` environment variable. The emitted transcript intentionally resembles MinGW/Windows GCC conventions.

## Integration Points
Tests can substitute this script for a real Windows GCC executable to verify that ccache parses `cc1.exe`-style probe output correctly on Windows-specific paths.

## Risks
Like the other fake compilers, it is brittle with respect to argument ordering and only models a small slice of compiler behavior. If ccache’s parser begins depending on additional transcript details, this fixture may become insufficient.

## Test/Build Signals
The script is a deterministic fixture for integration tests. Its Windows-specific stderr transcript is the relevant signal that tests are validating a Windows GCC parsing path instead of a generic Unix GCC path.
