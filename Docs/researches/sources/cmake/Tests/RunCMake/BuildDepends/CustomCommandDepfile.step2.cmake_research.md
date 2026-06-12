# Research: sources/cmake/Tests/RunCMake/BuildDepends/CustomCommandDepfile.step2.cmake

## Purpose
This step script mutates the `CustomCommandDepfile` test state between incremental builds so dependency scanning or regeneration behavior can be observed.

## Important APIs/Data Structures
Primary commands: `file()` Named artifacts: `/topccdep.txt`, `/topexedep.txt`, `/toplibdep.txt`, `/toplibdep2.txt`, `/DepfileSubdir/subccdep.txt`, `/DepfileSubdir/subexedep.txt`

## Control Flow
The active steps are mostly side effects from `file()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `/topccdep.txt`, `/topexedep.txt`, `/toplibdep.txt`, `/toplibdep2.txt`, `/DepfileSubdir/subccdep.txt`, `/DepfileSubdir/subexedep.txt`, the external `RunCMake` test harness module.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
