# Research: sources/gcc/contrib/reghunt/bin/gcc-build-full

## Purpose
Performs a full GCC configure, build, and install for a specific regression-hunt identifier using environment variables supplied by the `reghunt` configuration layer.

## Important APIs/Data Structures
Consumes `BUGID`, `REG_BUILDDIR`, `REG_GCCSRC`, `REG_PREFIX`, `REG_CONFOPTS`, `REG_LANGS`, and `REG_MAKE_J`. Per-run logs are written under `${REG_BUILDDIR}/logs/${BUGID}/${ID}` as `configure.log`, `make.log`, and `make.install.log`.

## Control Flow
The script creates a log directory, recreates `${REG_BUILDDIR}/obj`, records the active configuration variables, runs `configure`, then `make`, then `make install`, aborting immediately on any failure.

## Dependencies
Requires a buildable GCC source tree, writable build/prefix directories, shell, `make`, and the compiler prerequisites expected by GCC's top-level `configure`.

## Integration Points
This is a build backend for `reg-hunt`/`reg-test`, typically selected when the bug requires a full compiler installation rather than a single frontend executable.

## Risks
It always deletes and recreates the object directory, so it is destructive within the configured workspace. Because it builds and installs whole toolchains repeatedly, it is slower than the simpler builder and sensitive to host-environment drift.

## Test/Build Signals
The log files under the per-ID log directory are the primary signal. Exit status cleanly distinguishes configure, build, and install failures.
