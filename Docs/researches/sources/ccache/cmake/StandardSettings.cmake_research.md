# Research: sources/ccache/cmake/StandardSettings.cmake

## Purpose
This module defines the `standard_settings` interface target that centralizes forced `config.h` inclusion, optional coverage/sanitizer flags, Windows defines, and some compiler-mode normalization.

## Important APIs/Data Structures
- Interface target: `standard_settings`.
- Feature options: `ENABLE_COVERAGE`, `ENABLE_SANITIZER_ADDRESS`, `..._MEMORY`, `..._UNDEFINED_BEHAVIOR`, `..._THREAD`.
- Windows compile definitions: `WIN32_LEAN_AND_MEAN`, `_CRT_SECURE_NO_WARNINGS`, `_CRT_NONSTDC_NO_WARNINGS`.

## Control Flow
The module creates the interface target, attaches the appropriate `-include` or `/FI` forced-include option for `config.h`, then branches by compiler family. GCC/Clang builds may add `_GLIBCXX_ASSERTIONS`, coverage flags, sanitizers, and `StdAtomic` linkage checks; MSVC gets modern conformance and UTF-8 compile flags.

## Dependencies
It depends on `GenerateConfigurationFile.cmake` having produced `config.h` and on the helper module `StdAtomic.cmake`.

## Integration Points
- Linked privately by `ccache_framework` and other targets so compile settings are applied uniformly.
- Many platform-dependent source files rely on the forced config header.

## Risks
Because it is an interface target, every consumer inherits its compile and link flags. Enabling incompatible sanitizer combinations or using toolchains with partial support can break all targets at once.

## Test/Build Signals
The build graph itself validates this module: targets should compile with the generated config header and optional instrumentation flags applied correctly.
