# Research: sources/gcc/gcc/ginclude/stdalign.h

## Purpose
This header implements the standard `<stdalign.h>` compatibility layer, exposing `alignas` and `alignof` spellings for C and advertising the presence of alignment support macros.

## Important APIs/Data Structures
- Macros `alignas` and `alignof`, mapped to `_Alignas` and `_Alignof` in C.
- Feature macros `__alignas_is_defined` and `__alignof_is_defined`.
- Version gate that suppresses these definitions for post-C17 language modes where the standard treatment changed.

## Control Flow
The file is purely preprocessor logic. It first gates on language version, then avoids redefining the spellings in C++, and finally exposes the feature macros for both C and C++ users.

## Dependencies
It relies on `__STDC_VERSION__` and `__cplusplus` to decide which spellings should be visible. There are no external includes.

## Integration Points
This is an installed header for user code and standard-library compatibility. It does not expose GCC internal APIs, but it reflects how GCC maps standard alignment keywords across dialects.

## Risks
The main risk is language-version drift: the header intentionally does less in newer standards, so code that expects the macros in all modes may fail. The C++ path also carries a deprecation note for C++23, which matters for warning expectations.

## Test/Build Signals
Compile-only tests across C11, C17, C23, and C++11 through C++23 are the relevant signal. Expected outcomes are entirely about macro visibility and keyword compatibility.
