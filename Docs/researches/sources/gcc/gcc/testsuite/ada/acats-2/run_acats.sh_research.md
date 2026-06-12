# Research: sources/gcc/gcc/testsuite/ada/acats-2/run_acats.sh

## Purpose
This wrapper prepares the environment needed to run the Ada ACATS-2 suite against the just-built GNAT toolchain and then delegates execution to `run_all.sh`.

## Important APIs/data structures
- Shell variables `testdir`, `ROOT`, `BASE`, `PATH`, `ADA_INCLUDE_PATH`, `ADA_OBJECTS_PATH`, and `LD_LIBRARY_PATH` are the main state.
- The local shell `which()` helper normalizes command discovery across old `/bin/sh` implementations.
- Two generated wrapper scripts, `host_gnatchop` and `host_gnatmake`, deliberately clear Ada runtime path variables before invoking host tools.

## Control flow
The script first rejects direct invocation without `make check` populating `testdir`. It locates host Ada utilities, derives object-tree paths, exports Ada runtime variables, checks that `gnatlib` and `gnattools` exist, writes the host-tool wrapper scripts, lowers stack size to 16 MB for stack-checking tests, and finally `exec`s the per-suite `run_all.sh`.

## Dependencies
It depends on the surrounding DejaGnu/GCC test harness providing `testdir`, `PWDCMD`, a built object tree, and host-side `gnatchop`/`gnatmake`. It also assumes standard shell tools such as `type`, `whence`, `awk`, `dirname`, `chmod`, and `ulimit`.

## Integration points
This script is the suite entry point invoked by GCC's Ada testsuite machinery. The generated host wrappers are later consumed by `run_all.sh` when it preprocesses support sources with host tools while compiling actual tests with the target compiler.

## Risks
The environment setup is shell-fragile: unusual shells, missing `type -p`, or platform-specific `LD_LIBRARY_PATH` handling can break runs. Clearing Ada path variables in wrapper scripts is necessary to avoid accidentally using target runtimes with host tools, so regressions here can create hard-to-diagnose cross/host contamination.

## Test/build signals
Successful ACATS startup, successful wrapper creation, and absence of early "gnatlib missing" or "gnattools missing" exits are the immediate signals. The script itself does not validate test outcomes; it only hands control to `run_all.sh`.
