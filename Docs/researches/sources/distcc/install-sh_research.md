# Research: sources/distcc/install-sh

## Purpose
Implements a portable shell-based installer for one file or one directory target at a time. It exists as build-system infrastructure so distcc can install binaries, scripts, or directories without depending on a platform-specific `install` utility.

## Important APIs/Data Structures
- Option parsing supports `-c`, `-d`, `-m`, `-o`, `-g`, `-s`, `-t=...`, and `-b=...`.
- Command variables such as `mvprog`, `cpprog`, `chmodprog`, `mkdirprog`, and `rmprog` allow environment overrides.
- Temporary target `dsttmp=$dstdir/#inst.$$#` stages file installation before rename.

## Control Flow
The script parses flags and positional arguments, validates source and destination inputs, derives the destination directory, creates missing parent directories, and then takes one of two paths. In directory mode it creates or reuses the directory and applies ownership or permission commands. In file mode it computes the transformed destination name, copies or moves the source to a temporary file, applies ownership/strip/mode operations, deletes any existing final target, and renames the temp file into place.

## Dependencies
Depends on standard POSIX shell behavior plus utilities such as `mv`, `cp`, `chmod`, `chown`, `chgrp`, `strip`, `rm`, `mkdir`, `basename`, and `sed`.
- Many of those can be overridden through environment variables for portability.

## Integration Points
Integrates with Autotools-style build and install steps.
- Provides a fallback installer for environments where native `install` has incompatible behavior or is unavailable.

## Risks
The script is intentionally conservative and old-shell compatible, so quoting and whitespace handling are less robust than in modern shell code.
- It handles only one source at a time, and transformation logic relies on external `sed`, making unusual filenames or shell environments a risk.
- Error recovery is partial: some failures after temp-file creation rely on the shell `trap` and external commands cleaning up correctly.

## Test/Build Signals
Strong build-system signal rather than runtime application logic.
- Its comments explicitly frame it as a compatibility replacement for `install`, indicating importance during packaging and `make install` flows.
