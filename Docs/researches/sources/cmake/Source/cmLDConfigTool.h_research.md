# Research: sources/cmake/Source/cmLDConfigTool.h

## Purpose
Declares the abstract interface for querying dynamic-loader search paths during runtime dependency analysis.

## Important APIs/Data Structures
- Holds protected `cmRuntimeDependencyArchive* Archive`.
- Constructor stores the archive context.
- Pure virtual `GetLDConfigPaths(std::vector<std::string>& paths)` defines the subclass contract.

## Control Flow
This is a strategy interface: subclasses provide the actual path-discovery algorithm.

## Dependencies
Depends on `<string>`, `<vector>`, and forward-declares `cmRuntimeDependencyArchive`.

## Integration Points
Used by runtime dependency resolution to swap platform-specific search-path collection logic behind one API.

## Risks
The interface assumes implementations report errors through the shared archive object rather than exceptions or return payloads.

## Test/Build Signals
Tests should focus on concrete implementations satisfying the vector-fill plus boolean-success contract.
