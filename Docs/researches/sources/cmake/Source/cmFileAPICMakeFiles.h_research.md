# Research: sources/cmake/Source/cmFileAPICMakeFiles.h

## Purpose
`cmFileAPICMakeFiles.h` declares the `cmakeFiles` file-API dump entry point. It provides the narrow interface used by `cmFileAPI` to obtain the JSON payload for this object kind without exposing the implementation helper class.

## Important APIs/data structures
- `extern Json::Value cmFileAPICMakeFilesDump(cmFileAPI& fileAPI, unsigned int version);`
- Depends only on forward declaration `class cmFileAPI` and `Json::Value`.

## Control flow
1. `cmFileAPI::BuildCMakeFiles` calls `cmFileAPICMakeFilesDump`.
2. The implementation constructs the `cmakeFiles` JSON object and returns it to `cmFileAPI`, which then adds `kind` and `version` metadata and writes the reply file.

## Dependencies
- `cmConfigure.h` inclusion for build configuration consistency.
- JSON value type from the vendored JSON library.
- Forward dependency on `cmFileAPI`.

## Integration points
- Acts as the handshake point between file-API protocol orchestration and the cmake-files object serializer.
- Keeps the implementation-specific `CMakeFiles` helper private to the `.cxx` translation unit.

## Risks
- The header is deliberately thin; any schema-version branching must be implemented entirely in the `.cxx` file because the interface does not communicate capability details beyond the raw `version` integer.

## Test/build signals
- No executable content here, but the single exported function is part of the set of object dumpers exercised by file-API integration tests.
