# Research: sources/cmake/Source/cmValue.h

## Purpose
Defines `cmValue`, a nullable view-like wrapper around `std::string const*`, plus helper predicates used throughout CMake to interpret variable values.

## Important APIs/Data Structures
`cmValue` stores a `std::string const*` and exposes pointer-like access, boolean conversion, `cm::string_view` conversion, truthiness helpers (`IsOn`, `IsOff`, `IsNOTFOUND`, `IsSet`, `IsInternallyOn`), comparison operators, and free helpers such as `cmIsOn`, `cmIsOff`, `cmNonempty`, and `cmIsInternallyOn`.

## Control Flow
Most logic is inline and delegates to static classifier functions implemented in `cmValue.cxx`. Dereference operators intentionally yield a shared empty string when the pointer is null, letting callers read through missing values without null checks.

## Dependencies
Includes `cmConfigure.h`, `<string>`, `<iosfwd>`, `<cstddef>`, and `cm/string_view`. It does not depend on heavier state or makefile headers, which keeps it usable as a foundational utility type.

## Integration Points
This is the common return type for many variable/property lookups in CMake. The header centralizes CMake-specific string semantics so higher-level code can ask domain questions like "is this OFF?" instead of open-coding string comparisons.

## Risks
The wrapper is deliberately implicit in several places, including conversion to `std::string const&`, which is convenient but can hide null-origin information from callers. Because it is non-owning, storing a `cmValue` past the lifetime of the underlying string remains the main correctness hazard.

## Test/Build Signals
Header-only operators and helpers make this file a compile-time dependency hotspot. Successful builds across many consumers are a strong signal that overload resolution and inline semantics remain stable.
