# Research: sources/ccache/cmake/Utils.cmake

## Purpose
This module provides shared CMake helper functions for feature-flag probing, dependency bookkeeping, summary printing, and lightweight header-only dependency downloads.

## Important APIs/Data Structures
- Flag helpers: `_generate_unique_has_flag_var_name`, `add_compile_flag_if_supported_ex`, `add_compile_flag_if_supported`.
- Dependency registry: internal cache list `dependencies`, plus `register_dependency` and `print_dependency_summary`.
- Header-only fetch helper: `add_header_only_library(lib_name ...)`.

## Control Flow
The file first defines compiler-flag probe helpers that avoid cache-key collisions. It then provides functions to record dependency tuples and print them in aligned form. Finally, it defines a small download-or-local helper that creates `dep_<name>` interface targets rooted at either a provided directory or a fetched header path.

## Dependencies
It depends on `CheckCXXCompilerFlag`, standard CMake string/list operations, and `file(DOWNLOAD)` when header-only dependencies are fetched remotely.

## Integration Points
- Used by many `Find*.cmake` modules for dependency registration and optional downloads.
- `DevModeWarnings.cmake` relies on the flag helpers.

## Risks
The download helper reports `file(DOWNLOAD)` status with a simplistic numeric comparison that may be fragile depending on how CMake formats the status list. Otherwise the module is foundational and low-risk but widely shared.

## Test/Build Signals
Most signals are indirect: successful capability probing, clean dependency summaries, and correct creation of `dep_*` interface targets across other modules.
