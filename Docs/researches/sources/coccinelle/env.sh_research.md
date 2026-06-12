# Research: sources/coccinelle/env.sh

## Purpose
This shell script prepares a runtime environment for using Coccinelle from a source tree. It exports variables needed to locate standard data files, dynamic libraries, Python modules, and the `spatch` executable.

## Important APIs/Data Structures
- Environment variables: `COCCINELLE_HOME`, `LD_LIBRARY_PATH`, `PYTHONPATH`, and `PATH`.
- Directory selection logic based on `$1`, `pwd`, and `dirname $0`.

## Control Flow
The script chooses a candidate source-tree directory, verifies that `standard.iso` exists there, falls back to the script directory if needed, prints guidance if neither location works, and otherwise exports the required environment variables. It appends the Coccinelle root and Python directory to search paths and always exports `PATH=$COCCINELLE_HOME:$PATH` at the end.

## Dependencies
It depends on standard POSIX shell features and a source tree containing `standard.iso` plus Python and shared-library artifacts in expected locations.

## Integration Points
The comments tie it to runtime file discovery described in `globals/cocciconfig.ml` and to optional Python support by exposing the `python` subdirectory on `PYTHONPATH`.

## Risks
The script must be sourced, not executed, or the exports will be lost. It assumes shell variable contents are safe to use unquoted in some tests and assignments, which can be fragile with spaces in paths.

## Test/Build Signals
This file is operational rather than compiled. A working source-tree run of `source env.sh` followed by `spatch --version` is the natural validation path.
