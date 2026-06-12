# Research: sources/cmake/Tests/FindOpenGL/Test/CMakeLists.txt

## Purpose
This file locates OpenGL and wires the result into the test build; defines build targets such as test_tgt, test_var, test_comp_none, test_comp_glx.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, cmake_policy, project, include, find_package, add_executable, target_link_libraries, add_test, target_include_directories, if.
- Imported targets or namespaces referenced: OpenGL::GLU, OpenGL::OpenGL, OpenGL::GL, OpenGL::GLX, OpenGL::EGL, OpenGL::GLES2, OpenGL::GLES3.
- Key CMake variables: OPENGL_INGLUDE_DIRS, OPENGL_LIBRARIES.
- Source/config inputs mentioned directly: main.c, main_gles2.c, main_gles3.c.

## Control Flow
- Starts by declaring the `TestFindOpenGL C` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for OpenGL before consumers are declared.
- Creates targets in sequence: test_tgt, test_var, test_comp_none, test_comp_glx, test_comp_glx_novnd, test_comp_egl.
- Registers test entry points: test_tgt, test_var, test_comp_none, test_comp_glx, test_comp_glx_novnd, test_comp_egl.

## Dependencies
- External package discovery depends on: OpenGL.
- Linked/imported targets include: OpenGL::GLU, OpenGL::OpenGL, OpenGL::GL, OpenGL::GLX, OpenGL::EGL, OpenGL::GLES2, OpenGL::GLES3.
- Local file dependencies referenced from this script: main.c, main_gles2.c, main_gles3.c.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindOpenGL C`.
- Test registrations present: test_tgt, test_var, test_comp_none, test_comp_glx, test_comp_glx_novnd, test_comp_egl, test_comp_both, test_comp_gles2.
- Build targets declared: test_tgt, test_var, test_comp_none, test_comp_glx, test_comp_glx_novnd, test_comp_egl, test_comp_both, test_comp_gles2.
- Positive configuration requires `find_package` to resolve OpenGL.
