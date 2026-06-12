# Research: sources/cmake/Source/cmLDConfigLDConfigTool.cxx

## Purpose
Implements the Linux `ldconfig`-backed provider for runtime dependency search paths.

## Important APIs/Data Structures
- `GetLDConfigPaths(std::vector<std::string>&)` is the only behavior.
- It resolves the executable from `CMAKE_LDCONFIG_COMMAND` or common sbin paths.
- It runs `ldconfig -v -N -X` through `cmUVProcessChain` and extracts directory prefixes with a regex.

## Control Flow
The method finds `ldconfig`, constructs the command, spawns it with stdout capture, scans each output line for `path:` patterns, appends matches to `paths`, waits for the process, and reports any spawn/wait/exit failures through the archive's error channel.

## Dependencies
Depends on `cmRuntimeDependencyArchive`, `cmList`, `cmSystemTools`, `cmUVProcessChain`, `cmUVStream`, and `cmsys::RegularExpression`.

## Integration Points
This is a concrete subclass of `cmLDConfigTool` used by runtime dependency resolution to seed system library search directories.

## Risks
It depends on external command availability and on the output format staying compatible with the regex. Non-zero exit or spawn failure is surfaced as a generic archive error.

## Test/Build Signals
Tests should cover explicit `CMAKE_LDCONFIG_COMMAND`, fallback lookup, parse of representative `ldconfig -v` output, and process failure paths.
