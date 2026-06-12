# Research: sources/bison/autopull.sh

## Purpose
Thin wrapper that sources the shared bootstrap function library and runs the network-fetching `autopull` phase.

## Important APIs/Data Structures
The file is intentionally small and declarative; its key “API” is the generated input it provides to surrounding Autotools or CI machinery.

## Control Flow
The file is largely declarative and is consumed directly by the surrounding build/test tooling rather than by a deep internal control flow.

## Dependencies
Depends directly on `bootstrap-funclib.sh` and the package `bootstrap.conf` conventions it loads.

## Integration Points
Bison bootstrap/build infrastructure.

## Risks
Risks are mostly operational: stale generated files, broken release packaging, drift in external tool assumptions, or scripts that silently stop updating the intended artifacts.

## Test/Build Signals
Build signal is mostly indirect: these scripts are validated by successful bootstrap/autogen flows rather than by embedded self-tests in this file.
