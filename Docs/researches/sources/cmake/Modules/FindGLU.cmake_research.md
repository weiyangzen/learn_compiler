# Research: sources/cmake/Modules/FindGLU.cmake

## Purpose
`FindGLU.cmake` is a compatibility shim for legacy callers that still request `GLU` directly. It does not perform independent discovery anymore and instead delegates to `FindOpenGL.cmake`.

## Important APIs/Data Structures
The only result variables set here are legacy outputs `GLU_LIBRARY` and `GLU_INCLUDE_PATH`, derived from `OPENGL_LIBRARIES` and `OPENGL_INCLUDE_DIR`. There are no imported targets or helper functions.

## Control Flow
The module emits an unconditional warning that `GLU` is obsolete and that callers should use `OpenGL` instead. It then includes `FindOpenGL.cmake`; if `OPENGL_GLU_FOUND` is true, it aliases OpenGL's result variables into the legacy GLU names.

## Dependencies
Its sole functional dependency is `FindOpenGL.cmake`. It also depends on the older `OPENGL_GLU_FOUND` and `OPENGL_*` variable contract exported by that module.

## Integration Points
This file exists for projects that still do `find_package(GLU)`. It keeps those callers limping along without requiring source changes, but the actual integration surface is `FindOpenGL`.

## Risks
The warning is only advisory, so stale consumers may continue using the deprecated package name indefinitely. Because the module is only an alias layer, any behavior drift in `FindOpenGL.cmake` propagates here immediately. There is no explicit `GLU_FOUND` normalization in this file.

## Test/Build Signals
Expected signals are the deprecation warning and successful population of `GLU_LIBRARY` / `GLU_INCLUDE_PATH` when `OPENGL_GLU_FOUND` is true. If OpenGL discovery changes or omits GLU support, this module silently stops yielding useful outputs beyond the warning.
