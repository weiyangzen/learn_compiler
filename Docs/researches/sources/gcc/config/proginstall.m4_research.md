# Research: sources/gcc/config/proginstall.m4

## Purpose
`proginstall.m4` backports a newer `AC_PROG_INSTALL` implementation so GCC can reliably locate a BSD-compatible install program even on older Autoconf baselines.

## Important APIs/Data Structures
The file conditionally defines `AC_PROG_INSTALL` for Autoconf versions before 2.62. It caches `ac_cv_path_install`, sets `INSTALL`, and substitutes `INSTALL_PROGRAM`, `INSTALL_SCRIPT`, and `INSTALL_DATA`.

## Control Flow
If `INSTALL` is unset, the macro walks `PATH`, filters out known broken or incompatible install implementations, and actively tests candidate programs by installing two temporary files into a temporary directory. A passing program is cached with `-c`; otherwise configure falls back to `install-sh`. It then populates the standard install-related substitutions.

## Dependencies
This file depends on `AC_CONFIG_AUX_DIR_DEFAULT` to find `install-sh` and on shell filesystem operations to validate multi-file install behavior.

## Integration Points
Any configure logic requiring installation helpers, including `po.m4`, depends on this macro when the project’s Autoconf baseline is old enough to need the backport.

## Risks
Active install-program testing mutates temporary files and assumes conventional install semantics. Rare vendor install tools may still pass the test while differing in edge-case flags or ownership behavior.

## Test/Build Signals
Configure prints `checking for a BSD-compatible install` and shows either the chosen program or the fallback shell script. Bad selections often surface later during `make install`.
