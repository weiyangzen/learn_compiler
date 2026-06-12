# Research: sources/cmake/Modules/CMakeTestRCCompiler.cmake

## Purpose
- Declares the RC compiler usable without running a real resource-only `try_compile`, because the module notes that such a probe is not currently supported.

## Important APIs/Data Structures
- Sets `CMAKE_RC_COMPILER_WORKS` as an internal cache entry with value `1`.

## Control Flow
- There is no branching beyond the explanatory comment; the module simply sets the success marker.

## Dependencies
- Depends on earlier RC compiler selection and later RC rule setup elsewhere.

## Integration Points
- Used during RC language enablement to unblock generation even though no true RC-only smoke test exists.

## Risks
- This can mask broken RC toolchains until an actual `.rc` build happens.

## Test/Build Signals
- The sole signal is `CMAKE_RC_COMPILER_WORKS=1`.
