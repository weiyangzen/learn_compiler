# Research: sources/gcc/contrib/regression/btest-gcc.sh

## Purpose
Builds GCC for a target, runs the compiler and optional GDB testsuites, compares current failures against a persistent baseline of expected passes, and records a regression state.

## Important APIs/Data Structures
State files under `STATE` include `RESULT`, `build_log`, `failed`, `passes`, and `regress`. Options can treat XPASS as FAIL and optionally keep learning new PASSes even during regressions. `TESTLOGS` is assembled dynamically based on which subtestsuites were built.

## Control Flow
The script parses options, recreates the build tree, configures and builds either a native bootstrap or cross compiler, runs `make -k check`, optionally runs the GDB testsuite against the just-built compiler, extracts FAIL/XPASS/PASS lines from all summary files, compares them against the stored `passes` set, updates the baseline when appropriate, and writes a final state such as `pass` or `regress-N`.

## Dependencies
Requires a GCC source tree, `make`, DejaGnu, optional GDB testsuite installation under the prefix, and host/target toolchain prerequisites.

## Integration Points
This is the core engine for the older `contrib/regression` automation framework, turning full builds into machine-readable regression state files.

## Risks
The pass-baseline mechanism can hide shifts in testsuite structure if not interpreted carefully, and the build/test environment is large enough that infrastructure failures can look like regressions. The script also performs destructive rebuilds of the specified build directory.

## Test/Build Signals
`RESULT` is the summary signal for automation, while `build_log`, `failed`, `passes`, and `regress` preserve detailed forensic data.
