# Research: sources/bison/build-aux/update-b4-copyright

## Purpose
In-place Perl updater for `b4_copyright` and `b4_copyright_years` argument lists.

## Important APIs/Data Structures
The file is intentionally small and declarative; its key “API” is the generated input it provides to surrounding Autotools or CI machinery.

## Control Flow
The file is largely declarative and is consumed directly by the surrounding build/test tooling rather than by a deep internal control flow.

## Dependencies
Executed as an in-place source-rewriting utility and therefore depends on predictable file syntax in the targeted inputs.

## Integration Points
Bison bootstrap/build infrastructure.

## Risks
Risks are mostly operational: stale generated files, broken release packaging, drift in external tool assumptions, or scripts that silently stop updating the intended artifacts.

## Test/Build Signals
The file contains little embedded self-check logic; validation mainly comes from the higher-level build or release path that consumes it.
