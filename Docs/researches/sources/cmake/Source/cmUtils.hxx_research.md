# Research: sources/cmake/Source/cmUtils.hxx

## Purpose
Provides a tiny inline helper that maps the make-system `VERBOSE` environment convention into CMake's internal notion of verbose mode.

## Important APIs/Data Structures
The file exports one inline function, `isCMakeVerbose()`, which returns true when `VERBOSE` is set and `CMAKE_NO_VERBOSE` is not set.

## Control Flow
The helper is a single boolean expression. It treats `CMAKE_NO_VERBOSE` as an override that suppresses verbose behavior even when `VERBOSE` is present.

## Dependencies
It includes `cmsys/SystemTools.hxx` for `cmSystemTools::HasEnv`.

## Integration Points
This helper is intended for code paths that want make-style verbosity behavior without duplicating environment checks. The comment explicitly mentions Eclipse generator behavior as the reason for the suppression variable.

## Risks
Because the logic is inline and global, any semantic change affects all call sites at once. It also relies only on environment-variable presence, not value contents, which may surprise callers expecting `"0"` or empty-string handling.

## Test/Build Signals
There are no direct tests in the file. Being header-only, its main build signal is ODR-safe inclusion and correct inlining across translation units.
