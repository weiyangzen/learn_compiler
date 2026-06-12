# Research: sources/cmake/Source/cmSpdxSerializer.h
## Purpose
Declares the concrete SPDX JSON serializer used to implement the generic `cmSbomSerializer` interface.

## Important APIs/Data Structures
Key APIs are `BeginObject`, `BeginArray`, `EndObject`, `EndArray`, `AddReference`, `AddString`, `AddVisitable`, `AddVectorIfPresent`, and `WriteSbom`. The core mutable data is `Json::Value CurrentValue` plus the owned `Json::StreamWriter`.

## Control Flow
The interface is stateful: callers drive object creation and field emission through virtual methods, and `WriteSbom` finalizes the current value to a stream. `GetJson()` exposes the current JSON tree for inspection or testing.

## Dependencies
Depends on JsonCPP, `<ostream>`, `cmSbomSerializer.h`, and `cmSbomObject` through the inherited interface.

## Integration Points
This type is plugged into SPDX model objects in `cmSpdx.cxx`. It also provides the JSON-specific bridge between internal SBOM data and external file or stream consumers.

## Risks
The class has a single mutable `CurrentValue`, so concurrent use or accidental reuse across documents is unsafe. `CurrentKey` is declared but not used in the implementation, which suggests either dead state or an incomplete earlier design.

## Test/Build Signals
Compilation verifies that the JSON serializer fully implements the `cmSbomSerializer` virtual surface. Runtime validation depends on calling code checking `WriteSbom` and, if needed, `GetJson()`.
