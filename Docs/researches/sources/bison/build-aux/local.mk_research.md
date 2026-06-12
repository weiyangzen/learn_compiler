# Research: sources/bison/build-aux/local.mk

## Purpose
Small Automake fragment that adds build-aux support files to the distribution set.

## Important APIs/Data Structures
Prominent macros/variables: `EXTRA_DIST`.

## Control Flow
The file is largely declarative and is consumed directly by the surrounding build/test tooling rather than by a deep internal control flow.

## Dependencies
The file has few explicit dependencies beyond the surrounding build/test harness that invokes it.

## Integration Points
Bison bootstrap/build infrastructure. Exposed integration symbols include `EXTRA_DIST`. Its only integration job is to augment top-level `EXTRA_DIST` when the main `Makefile.am` includes `build-aux/local.mk`.

## Risks
Risks are mostly operational: stale generated files, broken release packaging, drift in external tool assumptions, or scripts that silently stop updating the intended artifacts.

## Test/Build Signals
The file contains little embedded self-check logic; validation mainly comes from the higher-level build or release path that consumes it.
