# Research: sources/cmake/Tests/RunCMake/XcFramework/create-library-common.cmake

## Purpose
Shared library-build recipe used by the plain-library XCFramework creation scenarios. It builds a static `mylib` archive for the active Apple platform and installs it into a platform-specific layout.

## Important APIs/Data Structures
Uses `enable_language(C)`, `add_library`, `install(TARGETS)`, and platform-specific Xcode attribute variables for bitcode. The main data items are `platform_name`, `CMAKE_SYSTEM_NAME`, and the installed `libmylib.a` artifact.

## Control Flow
The script enables C, adjusts bitcode attributes for Apple platforms, defines the static library from `mylib/mylib.c`, and installs it under `lib`.

## Dependencies
Depends on `mylib/mylib.c` and on the wrapper scenarios to provide the platform/toolchain context.

## Integration Points
Included by wrapper files like `create-library-ios.cmake` and `create-library-macos.cmake`.

## Risks
Relies on wrapper-supplied platform context; if variables such as deployment target or sysroot change, the produced archive layout remains simple but the surrounding matrix may fail.

## Test/Build Signals
A passing case yields an installed static library in the platform-specific build tree that can later be bundled into an XCFramework.
