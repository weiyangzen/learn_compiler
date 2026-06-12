# Research: sources/cmake/Utilities/cmcurl/CMake/FindWolfSSL.cmake

## Purpose
This module finds wolfSSL and exports it as `CURL::wolfssl`, including compatibility handling for deprecated variable names and platform-specific companion libraries.

## Important APIs/Data Structures
Inputs are `WOLFSSL_INCLUDE_DIR` and `WOLFSSL_LIBRARY`, with deprecated aliases `WolfSSL_INCLUDE_DIR` and `WolfSSL_LIBRARY`. Outputs are `WOLFSSL_FOUND`, `WOLFSSL_VERSION`, `_wolfssl_*` variables, and interface target `CURL::wolfssl`.

## Control Flow
The script first normalizes deprecated variables, then tries pkg-config, then optional upstream `wolfssl` CMake config, then manual header/library discovery. Manual mode extracts `LIBWOLFSSL_VERSION_STRING` from `wolfssl/version.h`. After a successful find it appends required Apple frameworks, Windows `crypt32`, or Unix `m` before exporting the imported target.

## Dependencies
It depends on `PkgConfig`, optional upstream wolfSSL config files, `FindPackageHandleStandardArgs`, the wolfSSL installation, and platform-specific frameworks or libraries.

## Integration Points
cmcurl TLS backend selection can consume `CURL::wolfssl` and automatically inherit both wolfSSL and required system link additions. The module also carries pkg-config metadata for packaging.

## Risks
Deprecated variable compatibility adds some maintenance overhead but helps avoid breaking older callers. The appended platform libraries are necessary for correct linkage, so manual linkage outside the target abstraction is risky.

## Test/Build Signals
Configuration status messages indicate which discovery path won and what version was found. A true `WOLFSSL_FOUND` and a defined `CURL::wolfssl` are the main signals.
