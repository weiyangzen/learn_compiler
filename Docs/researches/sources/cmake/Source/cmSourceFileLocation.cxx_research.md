# Research: sources/cmake/Source/cmSourceFileLocation.cxx

## Purpose
Implements the source-file location abstraction that tracks how much is known about a source reference’s directory and extension.

## Important APIs/data structures
Key APIs are the constructors, `DirectoryUseSource`, `DirectoryUseBinary`, `GetFullPath`, `Matches`, and the internal helpers `UpdateExtension`, `Update`, and `MatchesAmbiguousExtension`. The state is the associated `cmMakefile`, ambiguity flags, directory, and name.

## Control flow
Construction determines directory ambiguity from whether the input path is absolute and determines extension ambiguity from policies `CMP0115` and `CMP0187`. `UpdateExtension` checks whether the extension is recognized by the global generator or known by CMake, and falls back to on-disk existence checks in the source tree. `Matches` compares two locations across combinations of ambiguous/non-ambiguous directory and extension knowledge, possibly resolving ambiguity and updating the current instance with newly learned information.

## Dependencies
Uses `cmMakefile`, `cmGlobalGenerator`, `cmPolicies`, `cmSystemTools`, `cmStringAlgorithms`, `cmake`, and `MessageType` for internal error reporting.

## Integration points
`cmSourceFile` relies on this class to delay commitment to a concrete path while still supporting fuzzy historical source-file matching semantics.

## Risks
Matching logic is compatibility-sensitive and policy-sensitive. The code explicitly treats references from different relative directories as an internal error rather than a supported case. Changes here can alter which `cmSourceFile` instances are considered identical.

## Test/build signals
The ambiguity matrix around absolute/relative directories, known/unknown extensions, and new-policy no-ambiguous-extension behavior is the clearest local source of targeted test scenarios.
