# Research: sources/cmake/Modules/VTKCompatibility.cmake

## Purpose
Supplies legacy compatibility variables and guards for building against older VTK source trees, especially around utility directory locations and extension-header file paths.

## Important APIs/Data Structures
- Cache variables: `VTKFTGL_BINARY_DIR`, `VTKFREETYPE_BINARY_DIR`, `VTKFTGL_SOURCE_DIR`, `VTKFREETYPE_SOURCE_DIR`, `VTK_GLEXT_FILE`, `VTK_GLXEXT_FILE`, `VTK_WGLEXT_FILE`.
- Compatibility knob `TIFF_RIGHT_VERSION`.
- Guard macro `SOURCE_FILES`.

## Control Flow
- On Apple, sets `VTK_USE_COCOA` when older VTK trees expect it.
- Seeds cache paths to VTK utility binaries/sources and OpenGL extension headers.
- Sets `TIFF_RIGHT_VERSION` as a workaround for an old VTK bug.
- Defines `SOURCE_FILES` to hard-error if a pre-4.2 VTK tree is being built with a modern CMake.

## Dependencies
- Requires upstream variables like `VTK_BINARY_DIR` and `VTK_SOURCE_DIR`.
- Assumes old VTK directory structures and `ParseOGLExt` headers.

## Integration Points
- Consumed by older VTK build logic expecting these exact variables/macros to exist.
- The `SOURCE_FILES` macro intentionally intercepts builds of unsupported historical VTK versions.

## Risks
- Purely compatibility-focused and tied to long-obsolete VTK layouts.
- Cache defaults can become misleading if the source tree layout differs.
- The fatal `SOURCE_FILES` macro can be surprising because it shadows a generic-sounding identifier.

## Test/Build Signals
- Configure success is mostly silent unless the `SOURCE_FILES` guard is invoked, in which case it emits a `FATAL_ERROR`.
