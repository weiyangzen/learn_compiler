# Research: sources/cmake/Source/cmFileAPICommand.cxx

## Purpose
This file implements the `cmake_file_api()` command front-end, currently focused on the `QUERY` subcommand that registers project-level File API queries in the active `cmFileAPI` instance.

## Important APIs/Data Structures
- `cmFileAPICommand(std::vector<std::string> const&, cmExecutionStatus&)` is the exported command entry point.
- `handleQueryCommand` parses `API_VERSION`, `CODEMODEL`, `CACHE`, `CMAKEFILES`, and `TOOLCHAINS` arguments.
- `processObjectKindVersions` converts requested version strings into `(major, minor)` pairs and calls `cmFileAPI::AddProjectQuery`.
- `Arguments` uses `cmArgumentParser` and `ArgumentParser::NonEmpty` to enforce presence of values after keywords.
- Dispatch is done with `cmSubcommandTable`, currently containing only `"QUERY"`.

## Control Flow
- `cmFileAPICommand` rejects empty argument lists, then dispatches by subcommand name.
- `handleQueryCommand` parses keyword/value arguments after the subcommand, rejects unknown arguments, and validates that `API_VERSION` is an integer equal to `1`.
- The function retrieves the process-wide `cmFileAPI` object from `cmake` through `cmExecutionStatus -> cmMakefile -> cmake`.
- For each supported object kind, `processObjectKindVersions` tries the requested versions in order and accepts the first one that `AddProjectQuery` says is supported.
- Errors for different keywords are accumulated into an array and reported together instead of failing on the first unsupported object kind.

## Dependencies
- Uses `cmArgumentParser`, `cmExecutionStatus`, `cmMakefile`, and `cmake` for command parsing and interpreter state access.
- Depends on `cmFileAPI` and its `ObjectKind` enum plus `AddProjectQuery`.
- Uses `cmsysString_isdigit`, `std::atoi`, and string utilities from `cmStringAlgorithms`.

## Integration Points
- This command is the script-level entry point that bridges CMake language code to the File API query registration mechanism.
- Successful calls mutate the `cmFileAPI` object's project query set, which later affects File API reply generation during configure/generate.
- The version-selection loop means this command is the first enforcement point for which File API object schema versions a running CMake supports.

## Risks
- Version parsing is permissive around dotted strings and uses `std::atoi`, so malformed suffixes beyond the numeric prefix rely on earlier shape assumptions.
- The implementation is tightly coupled to the current object-kind list; new File API object kinds require parser, error-array, and dispatch updates in lockstep.
- Only API version `1` is accepted, so any future API-level upgrade requires explicit code changes here rather than falling through gracefully.

## Test/Build Signals
- Useful tests cover accepted and rejected `API_VERSION` values, malformed version strings, unsupported object versions, multiple object-kind requests, and unknown arguments.
- Build signals are straightforward: parser and dispatcher changes elsewhere must preserve the `cmFileAPI::ObjectKind` and `AddProjectQuery` interfaces used here.
