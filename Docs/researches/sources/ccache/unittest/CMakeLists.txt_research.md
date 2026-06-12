# Research: sources/ccache/unittest/CMakeLists.txt

## Purpose
This CMake file defines the main `unittest` executable, selects which unit-test source files participate by platform/feature, and registers the target with CTest.

## Important APIs/Data Structures
- `source_files` is a curated list of test translation units plus `main.cpp` and `testutil.cpp`.
- `if(INODE_CACHE_SUPPORTED)` conditionally appends `test_inodecache.cpp`.
- `if(WIN32)` conditionally appends `test_bsdmkstemp.cpp`.
- `file(GLOB headers *.hpp)` adds local test headers as sources for IDE visibility.
- `add_executable(unittest ${source_files})` creates the test binary.
- `target_link_libraries(unittest PRIVATE standard_settings standard_warnings ccache_framework dep_doctest)` links against the framework and doctest.
- `add_test(NAME unittest COMMAND unittest)` registers the binary with CTest.

## Control Flow
Configuration first builds the source list, optionally adds feature/platform-specific tests, then creates and links the executable. There is a targeted MSVC workaround disabling `/Zc:preprocessor` for one source file under certain compiler and SDK-version conditions. Finally, the target include directories are configured and the executable is registered as a CTest test.

## Dependencies
This file depends on the many listed unit test sources, `ccache_framework`, the doctest dependency target, and generated headers in `${CMAKE_BINARY_DIR}`. The MSVC workaround also depends on specific compiler and Windows SDK version checks.

## Integration Points
This is the entry point for the C++ unit-test suite, complementing the shell-based integration tests under `test/`. Platform-gated inclusion of `test_bsdmkstemp.cpp` ties directly into the Windows compatibility layer.

## Risks
The source list is manually maintained, so omitted files will silently not run. The source-property workaround references `test_util_DirEntry.cpp`, which must match the actual filename casing/path expectations of the build. Platform-specific gating means some logic is only exercised in certain CI jobs.

## Test/Build Signals
This file is the central build signal for the C++ unit suite: successful linking of `unittest` and registration with CTest indicate the framework and test sources are in sync. Feature-gated additions such as `test_bsdmkstemp.cpp` signal platform-specific coverage.
