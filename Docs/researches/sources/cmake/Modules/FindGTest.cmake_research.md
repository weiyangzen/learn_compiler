# Research: sources/cmake/Modules/FindGTest.cmake

## Purpose
`FindGTest.cmake` locates GoogleTest and optional GoogleMock, preferring upstream config-mode packages when available and falling back to manual library/header probing otherwise. It also preserves legacy variable and target names for old consumers.

## Important APIs/Data Structures
Public outputs include `GTest_FOUND`, `GTEST_INCLUDE_DIRS`, `GTEST_LIBRARIES`, `GTEST_MAIN_LIBRARIES`, `GTEST_BOTH_LIBRARIES`, `GMock_FOUND`, and imported targets `GTest::gtest`, `GTest::gtest_main`, `GTest::gmock`, `GTest::gmock_main`, plus deprecated wrappers `GTest::GTest` and `GTest::Main`. Key helpers are `__gtest_append_debugs`, `__gtest_find_library`, `__gtest_determine_library_type`, `__gtest_import_library`, and `__gtest_define_backwards_compatible_library_targets`.

## Control Flow
The module first includes `GoogleTest.cmake`, then tries `find_package(GTest QUIET NO_MODULE)`. If config mode succeeds, it validates with `HANDLE_COMPONENTS CONFIG_MODE`, maps compatibility variables, defines deprecated targets, and returns. Otherwise it sets MSVC-specific search suffixes, finds headers and release/debug libraries for gtest and gmock, validates the core gtest artifacts, infers whether gmock is available, optionally finds `Threads`, and creates imported targets with proper interface link dependencies and Windows shared-library handling.

## Dependencies
Dependencies include `GoogleTest.cmake`, `FindPackageHandleStandardArgs`, and optionally `Threads`. The fallback path honors `GTEST_ROOT` and `GTEST_MSVC_SEARCH`.

## Integration Points
Downstream tests use `find_package(GTest REQUIRED)` and link one or more imported targets. This module also integrates with CMake's GoogleTest test-registration helpers by including `GoogleTest.cmake`.

## Risks
Fallback probing is highly naming-convention dependent, especially on Windows where `/MD` vs `/MT` variants drive search paths and suffixes. The module treats `gtest_main` as part of standard success criteria in module mode, which can reject lean installations that only ship `gtest`. Windows shared-library detection inspects library contents heuristically rather than relying on an explicit package description.

## Test/Build Signals
Good signals are either a clean config-mode early return or successful fallback creation of `GTest::gtest` and `GTest::gtest_main`, with `GMock_FOUND` reflecting optional mock libraries. Build diagnostics improve when `Threads::Threads` is found and linked transitively. Typical failure signals are missing `gtest/gtest.h`, absent `gtest_main`, or mismatched runtime-flavor libraries under MSVC.
