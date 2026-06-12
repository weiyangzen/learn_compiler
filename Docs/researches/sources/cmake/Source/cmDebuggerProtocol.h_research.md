# Research: sources/cmake/Source/cmDebuggerProtocol.h

## Purpose
Declares CMake-specific DAP protocol structs used to customize the debugger initialization handshake. It extends the standard initialize request/response model with CMake version information and capability flags.

## Important APIs/Data Structures
The file defines `dap::CMakeVersion`, `dap::CMakeInitializeResponse`, and `dap::CMakeInitializeRequest`, each followed by `DAP_DECLARE_STRUCT_TYPEINFO`. The response embeds a large set of optional capability fields plus a required `cmakeVersion` payload.

## Control Flow
The structs act as typed protocol payloads; handlers in the adapter receive or return them during session initialization. Actual serialization logic is supplied in the companion `.cxx` file.

## Dependencies
Depends on `cppdap` protocol/types support and optional helpers. The declarations live in `namespace dap` so they integrate directly with session handler templates.

## Integration Points
This header underpins the adapter's custom initialize request handling and exception-filter capability advertisement. It is the schema contract between CMake and compatible debugger clients.

## Risks
Because the response mirrors many standard DAP capabilities, it is easy for the declarations to diverge from what the adapter actually supports. The inheritance from `Request` and `Response` also means protocol naming and field spelling must remain exact.

## Test/Build Signals
Schema changes here need serialization coverage and client handshake tests. Compile-time visibility is broad because the adapter includes this header directly.
