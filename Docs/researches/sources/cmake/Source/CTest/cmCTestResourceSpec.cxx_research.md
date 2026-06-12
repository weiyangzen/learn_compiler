# Research: sources/cmake/Source/CTest/cmCTestResourceSpec.cxx

## Purpose
This file parses CTest resource specification JSON files into an in-memory model. It validates schema, identifier syntax, and supported version before exposing socket-local resource inventories to the scheduler.

## Important APIs/Data Structures
- Uses `cmJSONHelperBuilder` to declaratively assemble parsing helpers for version objects, resource lists, resource maps, socket objects, and the root object.
- Regexes `IdentifierRegex` and `IdRegex` constrain resource-type names and resource ids.
- `cmCTestResourceSpec::ReadFromJSONFile` is the main entry point and stores errors in `parseState`.
- Equality operators for `cmCTestResourceSpec`, `Socket`, and `Resource` support state comparison.

## Control Flow
- `ReadFromJSONFile` initializes `parseState` with the file path and root JSON value.
- It first validates `version.major/minor`, requiring exactly `1.0`; unsupported versions simply return `false`.
- It then parses the root `local` socket description into `LocalSocket.Resources`.
- Helper functions reject malformed ids, malformed socket arrays, invalid resource objects, or unexpected resource-type keys, and attach errors to `parseState`.

## Dependencies
- Depends on CMake JSON helpers, `cmJSONState`, JsonCpp value objects, and `cmsys::RegularExpression`.
- Error lambdas are declared in the companion header namespace and reused here.

## Integration Points
- `cmCTestMultiProcessHandler::InitResourceAllocator` calls `ReadFromJSONFile` before converting the result into an allocator.
- Any generated or user-specified resource spec file must satisfy this exact schema.

## Risks
- Only version `1.0` is accepted, so schema evolution requires explicit code changes.
- Socket parsing accepts at most one socket entry in the current implementation; anything larger is rejected.
- Validation is strict about identifier syntax and absolute parsing success, which is good for safety but unforgiving for slightly malformed user files.

## Test/Build Signals
- `parseState.GetErrorMessage()` provides rich observable diagnostics for invalid files.
- Equality operators and pure parsing logic make this a good target for focused JSON fixture tests.
- The GCC warning suppression around `ResourceIdHelper` is a build-compatibility signal for newer compilers.
