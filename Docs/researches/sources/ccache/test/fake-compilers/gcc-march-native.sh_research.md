# Research: sources/ccache/test/fake-compilers/gcc-march-native.sh

## Purpose
This script is the Unix-style GCC counterpart to the Windows fake compiler, used to emulate GCC driver probing for `-march=native`-related tests.

## Important APIs/Data Structures
- It handles `-###`, `-E`, and normal compile modes.
- The `-###` branch emits mock GCC stderr output with `/example/cc1 -E -quiet $CC1_ARGS` and prints `bin/cc1`.
- Output files receive `preprocessed` or `compiled` marker content based on mode.

## Control Flow
The script first captures all arguments in an array. In probe mode it prints a canned GCC transcript that includes the synthetic `cc1` command line. In preprocessing mode it writes a marker file. Otherwise it behaves like a compilation pass and writes a different marker file.

## Dependencies
It depends only on Bash and `CC1_ARGS`. No project binaries or external tools are required.

## Integration Points
Used by integration tests that need deterministic GCC probe output without depending on the host compiler. It complements the Windows fake compiler so ccache can test both transcript styles.

## Risks
The script assumes the destination file is always at `args[$#-2]`, which is tightly coupled to how the tests invoke it. It also omits many real GCC behaviors, so it should remain confined to narrowly scoped fixture usage.

## Test/Build Signals
The test signal is its role as a controllable stand-in for GCC when verifying parsing of `cc1` output and architecture-native probing logic.
