# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/CoreFoundation/CFAvailability.h

## Purpose
This header supplies compatibility macros that let the CoreFoundation stub headers express Apple-style availability and enum declarations without requiring a specific compiler feature set. It is a lightweight portability layer for the rest of the GNUStep CoreFoundation subset.

## Important APIs/Data Structures
The key items are fallback definitions for `__has_feature`, `__has_attribute`, and `__has_extension`, plus the `CF_ENUM` and `CF_OPTIONS` macros. In C++11 mode, those macros expand to typed enums using `enum : _type`; otherwise they fall back to plain `enum` while still binding the public typedef name.

There are no runtime data structures or functions. Everything here is preprocessor infrastructure.

## Control Flow
Control flow is purely conditional compilation. The file first normalizes feature-detection macros so downstream headers can use them unconditionally, then it chooses a strongly typed or legacy enum expansion strategy based on language mode.

That sequencing matters because later CoreFoundation headers can write one enum form and rely on this header to smooth over compiler differences.

## Dependencies
The file is self-contained and does not include other headers. It is pulled in by `CFBase.h`, which makes it foundational to the rest of the local CoreFoundation declarations.

Its behavior depends on the compiler’s `__cplusplus` value and the presence or absence of native `__has_*` support.

## Integration Points
Every other local CoreFoundation header that uses `CF_ENUM`, `CF_OPTIONS`, or feature checks integrates through this file. It is the shared compatibility contract that keeps the stub headers parseable in C, C++, Objective-C, and Objective-C++ configurations.

For GCC tests, this reduces dependence on exact Clang-style preprocessor behavior while preserving enough source compatibility to mirror Apple header patterns.

## Risks
The macros intentionally approximate Apple header behavior rather than fully reproduce it. That means subtleties around enum scoping or compiler diagnostics may differ from real SDK headers.

The fallback `__has_extension` definition is simplistic and delegates to `__has_feature`, which is good enough for these stubs but not a complete emulation.

## Test/Build Signals
The presence of `CF_ENUM` and `CF_OPTIONS` is the main build signal, since many downstream headers need them to match modern declaration syntax. The file’s lack of includes and functions also signals that it is pure portability scaffolding rather than a semantic API surface.

Successful downstream parsing of typed enums in Objective-C++ mode is the most important observable effect.
