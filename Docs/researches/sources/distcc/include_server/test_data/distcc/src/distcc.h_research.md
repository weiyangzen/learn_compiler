# Research: sources/distcc/include_server/test_data/distcc/src/distcc.h

## Purpose
Defines shared distcc core types, portability macros, constants, logging helpers, and function prototypes used across the client/server codebase.

## Important APIs/Data Structures
- Attribute and utility macros: `NORETURN`, `UNUSED`, `WARN_UNUSED`, `dcc_trace_argv`.
- Enums: `dcc_compress`, `dcc_cpp_where`, and `dcc_protover`.
- Network/build constants: `DISTCC_DEFAULT_PORT`, `DISTCC_DEFAULT_STATS_PORT`, `MAXPATHLEN`.
- Large prototype surface covering hosts, RPC, compression, arguments, tempfiles, cleanup, cpp, filenames, I/O, file loading, pumping, and mapping.

## Control Flow
This header is declarative. It centralizes the contracts that let `distcc.c` and the surrounding modules call into host parsing, remote RPC, local preprocessing, file transfer, and cleanup subsystems.

## Dependencies
Includes `<sys/types.h>` and `state.h`, forward-declares `struct dcc_hostdef`, and assumes logging support such as `rs_trace_enabled()` and `rs_trace()` from `trace.h`.

## Integration Points
It is the main internal glue header for the distcc fixture sources. Many other listed files either include it directly or rely on the enums and declarations it exposes.

## Risks
The header’s breadth makes it easy for modules to accrete hidden coupling. Prototype drift, conditional macro behavior, and platform-specific typedef logic are all realistic maintenance hazards.

## Test/Build Signals
This is a high-value parser fixture because it combines macros, enums, forward declarations, declarations with attributes, and cross-module APIs in one file.
