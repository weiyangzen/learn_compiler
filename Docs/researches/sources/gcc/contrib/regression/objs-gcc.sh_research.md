# Research: sources/gcc/contrib/regression/objs-gcc.sh

## Purpose
Builds and installs enough toolchain components and test assets needed by the `contrib/regression` framework to test GCC and related tools.

## Important APIs/Data Structures
Like `btest-gcc.sh`, it writes `RESULT`, `build_log`, `failed`, `passes`, and `regress` paths under `STATE`, though this script mainly drives setup rather than comparison. It computes canonical build/host/target triplets and may populate `$PREFIX/share/gdb-testsuite`.

## Control Flow
The script recreates the build directory, configures for the selected target, builds and installs either GDB/DejaGnu/LD or a compiler toolchain depending on host-target relationships, optionally copies the GDB testsuite into the installation prefix, and finally writes `pass` to `RESULT`.

## Dependencies
Requires GCC/binutils/GDB sources in the expected tree layout, `make`, `cpio`, and a writable install prefix.

## Integration Points
This is a provisioning step for regression-testing environments, producing the installed tools and testsuite assets that later test scripts consume.

## Risks
It is destructive to the chosen build directory and partly to the install prefix. Behavior varies sharply based on target/host combinations and historical tree layouts.

## Test/Build Signals
`RESULT=pass` indicates setup success. The build log and installed files under the prefix provide the detailed signal.
