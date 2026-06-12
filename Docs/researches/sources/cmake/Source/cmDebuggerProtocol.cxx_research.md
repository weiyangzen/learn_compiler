# Research: sources/cmake/Source/cmDebuggerProtocol.cxx

## Purpose
Provides the `cppdap` type-info registrations for CMake-specific DAP protocol extensions. Without these definitions, the custom initialize request/response payloads could not be serialized or parsed by the session layer.

## Important APIs/Data Structures
The file implements `DAP_IMPLEMENT_STRUCT_TYPEINFO` for `CMakeVersion`, `CMakeInitializeResponse`, and `CMakeInitializeRequest`. These macros enumerate every field that participates in protocol marshaling.

## Control Flow
There is no runtime algorithm beyond static type registration. When the DAP session sends or receives one of the custom structs, `cppdap` uses the declared type info to map JSON payloads to C++ fields and back.

## Dependencies
Depends on `cmDebuggerProtocol.h` and `cppdap`'s reflection macros. The field list must stay synchronized with the struct declarations in the header.

## Integration Points
Used indirectly by `cmDebuggerAdapter`, which registers handlers returning or accepting these custom request/response types during initialization. It is therefore part of the debugger protocol boundary rather than the interpreter core.

## Risks
The implementation is entirely schema synchronization work: missing or renamed fields silently change protocol compatibility with debugger clients. Because the initialize response includes many optional capability flags, omissions here can look like feature loss rather than obvious errors.

## Test/Build Signals
Compile-time failures catch gross macro misuse, but protocol handshake tests are what prove the advertised fields are actually serialized. Changes should be validated against a real DAP client or golden JSON fixtures.
