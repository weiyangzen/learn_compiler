# Research: sources/cmake/Source/cmPlistParser.h

- Purpose: Declares the helper that converts an Apple plist file into a `Json::Value`.
- Important APIs/data structures: Single API `cmParsePlist(std::string const&) -> cm::optional<Json::Value>`.
- Control flow: The header only exposes the conversion contract; the implementation shells out through `plutil` and parses the resulting JSON.
- Dependencies: Depends on `cm::optional` and a forward declaration of `Json::Value`.
- Integration points: Used by Apple-platform code that prefers consuming plist metadata as JSON-like structures within CMake.
- Risks: The function contract hides an external tool dependency and possible platform limitation; callers only get success/failure, not detailed diagnostics.
- Test/build signals: Integration tests need a host with `plutil` and should exercise both valid plist conversion and failure paths.
