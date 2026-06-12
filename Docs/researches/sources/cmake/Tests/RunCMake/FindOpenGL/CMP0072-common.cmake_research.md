# Research: sources/cmake/Tests/RunCMake/FindOpenGL/CMP0072-common.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `FindOpenGL`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Important CMake commands: `find_package`, `message`. Key variables: `OPENGL_INCLUDE_DIR`, `OPENGL_GLU_INCLUDE_DIR`, `OPENGL_GLX_INCLUDE_DIR`, `OPENGL_gl_LIBRARY`, `OPENGL_opengl_LIBRARY`, `OPENGL_glx_LIBRARY`, `OPENGL_glu_LIBRARY`.

## Control Flow
The script is procedural CMake: it sets variables, then performs package discovery.

## Dependencies
The file depends on `OpenGL`, `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindOpenGL` policy `CMP0072` behavior checks; the generic `RunCMake` test driver; peer fixtures such as `CMP0072-NEW.cmake`, `CMP0072-OLD.cmake`, `CMP0072-WARN-stderr.txt`, `CMP0072-WARN.cmake`.

## Risks
Key risks: the script is brittle to path-layout or naming changes because fixtures are intentionally minimal and tightly scoped.

## Test/Build Signals
Test and build signals: primary signal is whether package discovery succeeds and which variables/targets are set.
