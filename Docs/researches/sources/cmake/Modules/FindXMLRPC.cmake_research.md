# Research: sources/cmake/Modules/FindXMLRPC.cmake

## Purpose
This module discovers XML-RPC C/C++ headers and libraries by interrogating the external `xmlrpc-c-config` helper rather than searching the filesystem directly first. It supports optional component names by forwarding them to that config script.

## Important APIs/Data Structures
- Result variables: `XMLRPC_FOUND`, `XMLRPC_INCLUDE_DIRS`, `XMLRPC_LIBRARIES`.
- Probe executable: `XMLRPC_C_CONFIG`.
- Intermediate parsed lists: `XMLRPC_C_CONFIG_CFLAGS`, `XMLRPC_LIBRARY_DIRS`, `XMLRPC_LIBRARY_NAMES`.

## Control Flow
The module first finds `xmlrpc-c-config`. If present, it runs `${XMLRPC_C_CONFIG} <components> --cflags`, parses `-I` options into `XMLRPC_INCLUDE_DIRS`, then runs `${XMLRPC_C_CONFIG} <components> --libs`, parses `-L` and `-l` flags, and resolves each named library with `find_library`. Any config-script failure or unresolved library clears the internal `XMLRPC_C_FOUND` flag. FPHSA then turns that state into `XMLRPC_FOUND`.

## Dependencies
- External `xmlrpc-c-config` utility.
- `FindPackageHandleStandardArgs`.
- Conventional library names emitted by the XML-RPC config script.

## Integration Points
Projects can request specific XML-RPC features as CMake components, and this module simply forwards those names to the upstream config tool. Downstream code usually consumes the flattened include-dir and library lists or wraps them in its own imported interface target.

## Risks
The module trusts the config script’s flag format and does not validate headers independently. It also emits plain `message(...)` errors instead of richer structured diagnostics. If the script reports libraries that are absent from the filesystem or incompatible with the current toolchain, discovery fails late.

## Test/Build Signals
Successful execution of `xmlrpc-c-config --cflags` and `--libs` is the primary signal. Secondary signals are successful `find_library` resolution for every `-l` entry and the final FPHSA pass.
