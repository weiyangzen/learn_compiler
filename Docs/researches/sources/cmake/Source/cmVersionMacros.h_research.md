# Research: sources/cmake/Source/cmVersionMacros.h

## Purpose
Defines preprocessor-level version predicates and encoding helpers used to reason about CMake version numbers at compile time.

## Important APIs/Data Structures
Key macros are `CMake_VERSION_PATCH_IS_RELEASE`, `CMake_VERSION_IS_RELEASE`, `CMake_VERSION_ENCODE_BASE`, `CMake_VERSION_ENCODE`, `CMV_STRINGIFY`, and `CMake_VERSION_DEVEL`. They operate on the generated version macros from `cmVersionConfig.h`.

## Control Flow
The file is entirely preprocessor-driven. It derives release-vs-development status from the patch field, encodes `(major, minor, patch)` into a sortable 64-bit integer, and computes a development-version string that either reflects the configured tree or a future target version.

## Dependencies
Includes `cm3p/kwiml/int.h` for fixed-width integer macro support and `cmVersionConfig.h` for configured version constants.

## Integration Points
These macros are intended for compile-time gating, generated strings, and conditionals where calling into `cmVersion` would be too late or too expensive. The `CMake_VERSION_DEVEL` macro is especially aimed at generated text and compatibility guards.

## Risks
Macro-based APIs are global and unscoped, so naming collisions and unintended textual substitution are the main hazards. The patch-number encoding scheme also assumes a specific release-numbering policy; changing that policy would require synchronized updates here.

## Test/Build Signals
This file's main signal is successful preprocessing across supported compilers. Any breakage tends to appear as compile-time constant-expression failures rather than runtime bugs.
