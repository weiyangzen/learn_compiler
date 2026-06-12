# Research: sources/ccache/cmake/DevModeWarnings.cmake

## Purpose
This module defines an aggressive warning policy for developer-mode builds, with compiler-specific additions and suppressions.

## Important APIs/Data Structures
- Core list: `_clang_gcc_warnings`.
- Output list: `CCACHE_COMPILER_WARNINGS`.
- Helper APIs from `Utils.cmake`: `add_compile_flag_if_supported` and `_ex`.

## Control Flow
The module seeds common warning sets, optionally appends `-Werror` or `/WX`, then branches by compiler family. Clang gets capability-probed fine-grained enables/disables, GCC gets extra logical-op checking, and MSVC rewrites any preexisting `/W[0-4]` flags before installing a curated `/W4`-based policy.

## Dependencies
It depends on the current compiler ID and version, and on helper macros loaded earlier from `Utils.cmake`.

## Integration Points
- Included by `StandardWarnings.cmake` only when `CCACHE_DEV_MODE` is enabled.
- Its output list directly affects all project and test targets linked against `standard_warnings`.

## Risks
Warning policies encode toolchain quirks and issue links, so compiler upgrades can invalidate the assumptions. Because some warnings are enabled conditionally, reproducibility across toolchains is intentionally not perfect.

## Test/Build Signals
The build itself is the signal: successful compilation under stricter warnings shows the current source satisfies the active policy.
