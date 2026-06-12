# Research: sources/cmake/Source/cmVersion.h

## Purpose
Declares the public API for querying CMake's own version and for collecting dependency-version metadata.

## Important APIs/Data Structures
The file defines `cmVersion`, the `DependencyType` enum (`System` vs `Bundled`), and the `DependencyInfo` struct with `name`, `version`, `type`, and `cameFrom`. It declares static accessors for version components and `CollectDependencyInfo()`.

## Control Flow
This header does not execute logic, but it defines the shape of the runtime API. The dependency-reporting contract implies a single collected list of third-party components with provenance information.

## Dependencies
Only standard string/vector headers are required here, keeping the API broadly includable without dragging in third-party library headers.

## Integration Points
The version accessors are implemented in `cmVersion.cxx`, and dependency collection is implemented in `cmVersion_Dependencies.cxx`. Higher-level reporting code can include this one header and stay decoupled from the underlying discovery mechanisms.

## Risks
The struct is intentionally extensible-looking but ABI-sensitive. Adding fields or changing enum semantics would affect all callers serializing or displaying dependency information.

## Test/Build Signals
The header is cleanly separated from platform and third-party details. Build health depends on this interface remaining stable enough for both core version reporting and optional dependency enumeration code.
