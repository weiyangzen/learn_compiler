# Research: sources/gcc/gcc/statistics.h

## Purpose
Declares the public statistics and memory-statistics helper macros used by instrumented GCC builds.

## Important APIs/Data Structures
- Compile-time gate: `#if ! defined GATHER_STATISTICS` forces users to include this header only in statistics-enabled configurations.
- Macro families such as `GCC_MEM_STAT_ARGUMENTS`, `MEM_STAT_DECL`, `PASS_MEM_STAT`, and `CXX_MEM_STAT_INFO` thread source-location metadata through instrumented APIs.
- Declares `statistics_early_init`, `statistics_init`, `statistics_fini`, `statistics_fini_pass`, `statistics_counter_event`, and `statistics_histogram_event`.

## Control Flow
There is no runtime algorithm here, but the preprocessor control flow matters. When `GATHER_STATISTICS` is true, the macros expand to file/line/function arguments and defaulted C++ builtins; otherwise they collapse to empty forms so callers keep one source spelling across both build modes.

## Dependencies
Depends on `GATHER_STATISTICS` being defined by the build system and on the implementations in `statistics.cc`. It forward-declares `struct function` rather than pulling in heavy headers.

## Integration Points
This header is the public contract for instrumentation sites throughout GCC. Its macro layer is especially important for allocators or pass code that want optional provenance without duplicating signatures by hand.

## Risks
Preprocessor-heavy APIs can be fragile. Callers must use the exact macro pairs expected by the implementation or they can silently drop metadata or get signature mismatches between instrumented and non-instrumented builds.

## Test/Build Signals
The strongest signal is compile-time: the header intentionally errors out if `GATHER_STATISTICS` is not defined. Runtime behavior is provided by `statistics.cc`.
