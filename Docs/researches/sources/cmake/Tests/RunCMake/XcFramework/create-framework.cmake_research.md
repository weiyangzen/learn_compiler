# Research: sources/cmake/Tests/RunCMake/XcFramework/create-framework.cmake

## Purpose
Shared framework-build recipe for XCFramework creation. It flips framework mode on and reuses the common library logic, then installs public headers into the framework structure.

## Important APIs/Data Structures
Uses `set(CMAKE_FRAMEWORK ON)`, `include(create-library-common.cmake)`, and `install(FILES ... DESTINATION lib/mylib.framework/Headers)`.

## Control Flow
Enables framework output, includes the common library recipe, and then copies the public header into the framework header directory.

## Dependencies
Depends on `create-library-common.cmake` plus `mylib/include/mylib/mylib.h`.

## Integration Points
Wrapped by platform-specific `create-framework-*.cmake` entry files and later consumed by `xcodebuild -create-xcframework`.

## Risks
Header installation path assumptions are tied to framework layout conventions.

## Test/Build Signals
Success yields `mylib.framework` with a populated `Headers` directory in the install tree.
