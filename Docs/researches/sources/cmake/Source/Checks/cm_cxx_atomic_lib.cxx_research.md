# Research: sources/cmake/Source/Checks/cm_cxx_atomic_lib.cxx

## Purpose
Acts as the “needs explicit atomic library” probe source by reusing the common atomic test under a different configure-time link setup.

## Important APIs/Data Structures
- The file also just includes `cm_cxx_atomic.cxx`; the distinction comes from how the outer CMake probe links it.
- This wrapper exists so `cm_cxx_features.cmake` can rerun the same test with `atomic` in `LINK_LIBRARIES`.

## Control Flow
- It is only reached when the builtin-atomics probe fails on relevant Linux architectures.
- The same source is compiled again, but under an explicit atomic-library link context.

## Dependencies
- Depends on the included common atomic probe plus the caller-provided atomic library link flags.

## Integration Points
- Used by `cm_cxx_features.cmake` as the fallback atomics capability check.

## Risks
- A pass here means the language feature exists but the default link line was insufficient; build logic must preserve that distinction later.

## Test/Build Signals
- Signal is compile/link success only when linked with the explicit atomic library.
