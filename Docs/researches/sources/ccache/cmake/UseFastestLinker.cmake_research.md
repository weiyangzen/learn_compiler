# Research: sources/ccache/cmake/UseFastestLinker.cmake

## Purpose
This developer-mode optimization module probes for faster linkers (`lld` or `gold`) and injects the best available choice into the top-level build.

## Important APIs/Data Structures
- Options/inputs: `CCACHE_DEV_MODE`, `DISABLE_FASTEST_LINKER`, `ENABLE_IPO`, `USE_FASTER_LINKER`.
- Helper functions: `check_linker(linker)` and `use_fastest_linker()`.
- Probe results: `HAVE_LD_<NAME>`.

## Control Flow
The module exits early for non-dev builds, disabled probing, MSVC, IPO, or non-`x86_64` processors. Otherwise it defines probe helpers, prefers a version-matched `lld` for Clang, then generic `lld`, then `gold`, adding the first working `-fuse-ld=` flag via `link_libraries`.

## Dependencies
It depends on `try_compile`, the top-level call context, and compilers that support `-fuse-ld=...`.

## Integration Points
- Intended to be called only from the project top level.
- Reduces iteration latency for developers without changing user/release builds.

## Risks
Global linker injection via `link_libraries` is broad and can affect nested projects if misused. The processor guard is conservative, so some platforms may miss a potentially faster linker by design.

## Test/Build Signals
`STATUS` messages state whether probing was skipped and which linker, if any, was selected. Actual link speed improvements are an external performance signal.
