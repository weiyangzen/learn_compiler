# Research: sources/automake/lib/install-sh

## Purpose
`install-sh` is Automake's portable fallback installer for programs, scripts, directories, and data files. Projects use it when vendor `install` implementations are missing or inconsistent.

## Important APIs/Data Structures
- Primary operational state includes `doit`, `doit_exec`, path/manipulation tool variables, and option flags like directory creation, copying, stripping, owner/group, and mode settings.
- The script accepts BSD-style install semantics and exposes a long usage contract covering `-c`, `-d`, `-m`, `-o`, `-g`, `-s`, backup behavior, and destination interpretation.
- Internal control is mostly linear shell state rather than named functions, but the option parser and per-source install loop are the central structures.

## Control Flow
- Startup initializes tool variables and parses command-line options in a `while test $# -ne 0` loop.
- The script distinguishes directory-only creation from file installation, validates argument counts, and computes the effective destination.
- For file installs it iterates over source arguments, creates parent directories as needed, copies or moves into place, optionally strips, and then applies owner/group/mode.
- It preserves portability by routing around platform differences in `chmod`, `chown`, `strip`, and temporary file handling.

## Dependencies
- External tools include `mkdir`, `cp`, `mv`, `rm`, `ls`, `chmod`, `chown`, `strip`, `sed`, and sometimes a native `install` for compatibility checks.
- `AM_PROG_INSTALL_SH` in `m4/install-sh.m4` constructs the shell command that points configure-generated variables at this script.
- `AM_PROG_INSTALL_STRIP` relies on this script honoring `STRIPPROG` during `make install-strip`.

## Integration Points
- Shipped by `sources/automake/lib/local.mk` and marked executable for downstream `--add-missing` use.
- Referenced from `m4/install-sh.m4` and `m4/strip.m4`, making it part of configure-time substitution as `$(install_sh)` and `INSTALL_STRIP_PROGRAM`.
- Downstream generated makefiles use it as a drop-in portable installer.

## Risks
- It is deep in the install path for many generated builds, so regressions affect packaging, ownership, and strip behavior across many systems.
- Cross-compilation and privilege-sensitive options (`-o`, `-g`, `-s`) depend on host tool behavior and may fail differently by platform.
- Because it emulates many variants of `install`, option-compatibility changes are high-risk.

## Test/Build Signals
- Configure-time integration is signaled when `AM_PROG_INSTALL_SH` substitutes `install_sh`.
- `sources/automake/lib/local.mk` includes install-check logic that verifies distributed helper scripts, including this one, remain executable after installation.
- Runtime success is visible through correct destination files, created directories, and `install-strip` working via `INSTALL_STRIP_PROGRAM`.
