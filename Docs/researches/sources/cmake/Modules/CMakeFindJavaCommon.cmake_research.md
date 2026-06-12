# Research: sources/cmake/Modules/CMakeFindJavaCommon.cmake

## Purpose
This small helper normalizes `JAVA_HOME` discovery for higher-level Java find modules. It consolidates explicit variables, environment variables, and a macOS `java_home` query into a single `_JAVA_HOME` value and a flag describing whether it was explicitly supplied.

## Important APIs/data structures
The important variables are `_JAVA_HOME`, `_JAVA_HOME_EXPLICIT`, `_ENV_JAVA_HOME`, and `_CMD_JAVA_HOME`. They are not public APIs themselves, but they provide a common internal base for Java tool discovery elsewhere.

## Control flow
The file first checks the `JAVA_HOME` CMake variable and then the `JAVA_HOME` environment variable, accepting only directory values and marking explicitness when one is used. If neither is set and the host is Apple, it executes `/usr/libexec/java_home` and adopts the returned directory if the command succeeds. The result is a best-effort normalized Java home path plus explicitness metadata.

## Dependencies
The module depends on `JAVA_HOME` inputs, a directory check, and on macOS systems optionally providing `/usr/libexec/java_home`. It is intentionally simple and performs no direct `find_program` lookups itself.

## Integration points
Higher-level Java find modules use `_JAVA_HOME` as a hint root when searching for tools, headers, or runtime components. The explicitness flag lets callers distinguish a user-chosen location from an automatically inferred one.

## Risks
The module trusts `java_home` output on Apple and does not validate that the directory actually contains a matching toolchain for the caller's needs. On non-Apple systems without explicit `JAVA_HOME`, it contributes no fallback logic at all, so later find modules must carry the rest of the search strategy.

## Test/build signals
Success is simply a usable `_JAVA_HOME` directory and possibly `_JAVA_HOME_EXPLICIT` set true. Failure is mostly silent here and shows up later when dependent Java modules search without a strong home hint.
