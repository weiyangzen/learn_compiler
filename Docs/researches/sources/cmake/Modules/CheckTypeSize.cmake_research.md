# Research: sources/cmake/Modules/CheckTypeSize.cmake

## Purpose
Implements the heavy-duty type-size probe machinery that determines the size of a type, handles builtin versus typedef cases, and records additional metadata for use by generated configuration headers.

## Important APIs/Data Structures
Important entry points are `function(__check_type_size_impl ...)` and `function(CHECK_TYPE_SIZE TYPE VARIABLE)`. Important data include generated source names, `CMAKE_EXTRA_INCLUDE_FILES`, result maps, cached size variables, and optional link-directory state.

## Control Flow
The public function normalizes the request, chooses language/source naming, prepares include and link context, and delegates repeated compile logic into `__check_type_size_impl`. The implementation can compile small sources, inspect builtin availability, and populate both the main size cache entry and auxiliary map data for later consumption.

## Dependencies
This module depends on multiple standard CMake helpers, an enabled compiler for the selected language, and a working `try_compile()` path. The many `include()` statements and messages show that it handles numerous portability and fallback cases internally.

## Integration Points
It is a core configure-time building block for projects generating `config.h`-style headers or conditionally enabling code based on exact type widths.

## Risks
Type-size probing is easy to get wrong across cross-compiles, exotic ABIs, incomplete headers, and builtin-versus-typedef ambiguities. Because the module writes many cache variables, stale results can persist after toolchain changes.

## Test/Build Signals
Signals include the final cached size variable, any auxiliary per-type map output, and the detailed configure-log messages that accompany the multi-step probe process.
