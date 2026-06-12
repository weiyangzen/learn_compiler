# Research: sources/cmake/Modules/CMakeDependentOption.cmake

## Purpose
This module implements `CMAKE_DEPENDENT_OPTION`, a backward-compatible helper for exposing a boolean option only when its dependency condition is currently satisfied while preserving the user's last chosen value across reconfiguration cycles.

## Important APIs/Data Structures
- Macro `CMAKE_DEPENDENT_OPTION(option doc default depends force)`.
- Internal booleans `${option}_AVAILABLE` and `${option}_ISSET`.
- Uses cache type transitions between `BOOL` and `INTERNAL` to hide/show the option while preserving state.
- Reads policy `CMP0127` to decide whether `depends` should be interpreted as full `if()` condition syntax or the older semicolon-list behavior.

## Control Flow
- Reads `CMP0127`, then checks whether `${option}_ISSET` is a real preexisting saved value or just an undefined placeholder expansion.
- Evaluates dependencies either with `cmake_language(EVAL CODE ...)` under `CMP0127 NEW` or by tokenizing list elements under older behavior.
- If dependencies are met, it creates or refreshes a visible `option(...)`.
- Otherwise it hides the cache entry by converting it to `INTERNAL` and sets a local fallback value.

## Dependencies
- No external includes.
- Depends on policy behavior and core commands like `option`, `cmake_language`, and cache-property manipulation.

## Integration Points
- Used by many projects and modules to avoid cluttering GUIs with irrelevant switches.
- In script mode, related behavior falls back to ordinary variables rather than GUI cache exposure, per the module docs.

## Risks
- The macro relies on older undefined-variable string expansion patterns that are subtle and easy to misread.
- Under old policy behavior, complex conditions must be flattened manually and can be mis-tokenized.
- Policy differences can change meaning for projects that pass full condition syntax.

## Test/Build Signals
- No direct test commands in the file.
- Signals are correct cache visibility behavior, preservation of prior user values, and optional policy warning emission for unsupported complex conditions under old policy settings.
