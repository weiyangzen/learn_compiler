# Research: sources/cmake/Source/cmSetDirectoryPropertiesCommand.cxx

## Purpose
Implements `set_directory_properties()`, assigning property/value pairs to the current directory scope.

## Important APIs/data structures
The single entry point is `cmSetDirectoryPropertiesCommand`, which iterates over property/value pairs and delegates to `cmMakefile::SetProperty`.

## Control flow
The function validates non-empty input and an odd argument count with the leading `PROPERTIES` marker implied by the calling convention. It rejects attempts to set `VARIABLES`, and conditionally rejects `MACROS` depending on `CMP0217`. Remaining property/value pairs are written directly to the current makefile.

## Dependencies
Uses `cmExecutionStatus`, `cmMakefile`, and `cmPolicies`.

## Integration points
Acts as a directory-scope property command in the interpreter, mutating the current `cmMakefile`.

## Risks
This command enforces only a small set of special cases, so most validation is deferred to downstream property consumers. Policy-sensitive rejection of `MACROS` means behavior changes across policy modes.

## Test/build signals
Useful verification points are argument-count failures, `VARIABLES` rejection, and `MACROS` behavior under differing `CMP0217` settings.
