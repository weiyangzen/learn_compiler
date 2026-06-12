# Research: sources/cmake/Tests/RunCMake/XcodeProject-Device/EffectivePlatformNameOFF.cmake

## Purpose
Scenario that disables Xcode effective platform names globally and verifies a simple static library plus executable/install setup still configures correctly.

## Important APIs/Data Structures
Uses `enable_language(CXX)`, `set_property(GLOBAL PROPERTY XCODE_EMIT_EFFECTIVE_PLATFORM_NAME OFF)`, `set(CMAKE_MACOSX_BUNDLE true)`, `add_library`, `add_executable`, `target_link_libraries`, and `install(TARGETS ... ARCHIVE DESTINATION lib)`.

## Control Flow
The script enables C++, turns off emitted effective platform names, marks bundle mode on, creates a static library from `foo.cpp`, links an executable against it, and installs the archive.

## Dependencies
Depends on the Xcode generator honoring the global property and on local sample sources such as `foo.cpp` and `main.cpp` that live elsewhere in the same directory.

## Integration Points
Included via the generic XcodeProject-Device CMakeLists when this scenario name is selected.

## Risks
This protects a generator-wide behavior toggle, so regressions may appear as changed build-path layout or target naming rather than obvious compile errors.

## Test/Build Signals
A successful configure/generate/install path indicates that disabling effective platform names does not break the simple library/executable project shape.
