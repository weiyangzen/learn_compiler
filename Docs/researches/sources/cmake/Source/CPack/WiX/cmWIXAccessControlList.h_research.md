# Research: sources/cmake/Source/CPack/WiX/cmWIXAccessControlList.h

## Purpose
Declares the helper that maps installed-file ACL properties to WiX permission XML.

## Important APIs/Data Structures
- Constructor binds a logger, one `cmInstalledFile`, and a target `cmWIXSourceWriter`.
- `Apply()` is the public entry point.
- Private helpers parse and validate ACL entries and emit WiX attributes.

## Control Flow
The class is intentionally short-lived: instantiate around one installed file, call `Apply()`, and discard it.

## Dependencies
Depends directly on `cmInstalledFile`, `cmWIXSourceWriter`, and logging types.

## Integration Points
Used only by WiX file/directory writers when a staged file has `CPACK_WIX_ACL` metadata.

## Risks
The API does not surface structured validation results; callers only get a boolean and log output, so partial ACL emission can be hard to detect programmatically.

## Test/Build Signals
Compile-time coverage is narrow. Real confidence requires end-to-end XML generation with representative ACL strings.
