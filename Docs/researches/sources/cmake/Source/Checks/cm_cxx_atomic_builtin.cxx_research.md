# Research: sources/cmake/Source/Checks/cm_cxx_atomic_builtin.cxx

## Purpose
Acts as the “built-in atomics” probe source by including the common atomic test without adding extra libraries.

## Important APIs/Data Structures
- The file simply includes `cm_cxx_atomic.cxx`, making it a distinct translation unit name for configure-time feature tests.

## Control Flow
- The outer feature-check machinery compiles this file first to see whether the compiler/runtime can satisfy atomics without explicit `-latomic` or equivalent.

## Dependencies
- Depends entirely on the included common atomic probe and the default toolchain link behavior.

## Integration Points
- Used by `cm_cxx_features.cmake` through `cm_check_cxx_feature(atomic_builtin)`.

## Risks
- Because it is an include wrapper, any semantic change in the shared probe source affects both builtin and linked-library checks simultaneously.

## Test/Build Signals
- Signal is whether this wrapper compiles/links before the build falls back to the explicit atomic-library probe.
