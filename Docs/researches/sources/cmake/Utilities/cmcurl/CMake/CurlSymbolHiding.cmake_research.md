# Research: sources/cmake/Utilities/cmcurl/CMake/CurlSymbolHiding.cmake

## Purpose
This CMake module decides whether and how libcurl internal symbols should be hidden. It centralizes compiler- and platform-specific visibility policy so the rest of the build can consume a uniform set of symbol-hiding variables.

## Important APIs/Data Structures
The main variables are the `CURL_HIDDEN_SYMBOLS` option, `CURL_HIDES_PRIVATE_SYMBOLS`, `CURL_EXTERN_SYMBOL`, and `CURL_CFLAG_SYMBOLS_HIDE`. The file branches on compiler IDs such as Clang, GNU, SunPro, Intel, and MSVC, and on platforms like Windows, DOS, and Amiga.

## Control Flow
The script initializes the option, forces it off for debug Windows builds and a few legacy platforms, then computes the visibility strategy. For supported Unix-like compilers it sets visibility attributes and flags such as `-fvisibility=hidden`; for MSVC it either records that hidden exports are in effect or, when hiding is disabled, enables `CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS`.

## Dependencies
It depends on CMake’s compiler and platform variables and is meant to run as part of the cmcurl configuration stage. There are no external package dependencies here.

## Integration Points
Other cmcurl build scripts can consume `CURL_EXTERN_SYMBOL` and `CURL_CFLAG_SYMBOLS_HIDE` when compiling or exporting libcurl symbols. This module affects ABI surface, shared library size, and debug tooling behavior.

## Risks
Visibility handling is compiler-sensitive, and the GNU branch knowingly tolerates pre-4.0 behavior differences. The MSVC fallback notes that exporting all symbols can leak non-curl symbols, so toggling the option changes binary hygiene and possibly ABI expectations.

## Test/Build Signals
The main signal is configuration output and whether subsequent compile/link stages accept the selected visibility flags. There is no file-local runtime test in this subset.
