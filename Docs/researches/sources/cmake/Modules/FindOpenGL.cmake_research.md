# Research: sources/cmake/Modules/FindOpenGL.cmake

## Purpose

`FindOpenGL.cmake` discovers platform-specific OpenGL, GLU, and Linux GLVND components and publishes both legacy and componentized imported targets. Its main job is to reconcile very different platform models: Windows system libraries, macOS frameworks, classic Unix `libGL`, and Linux GLVND split libraries such as `libOpenGL`, `libGLX`, and `libEGL`.

## Important APIs/data structures

- Public entry point: `find_package(OpenGL [COMPONENTS ...])`.
- Imported targets:
  - `OpenGL::GL`
  - `OpenGL::GLU`
  - `OpenGL::OpenGL`
  - `OpenGL::GLX`
  - `OpenGL::EGL`
  - `OpenGL::GLES2`
  - `OpenGL::GLES3`
- Main result/cache variables:
  - `OpenGL_FOUND`
  - `OpenGL_OpenGL_FOUND`, `OpenGL_GLX_FOUND`, `OpenGL_EGL_FOUND`, `OpenGL_GLES2_FOUND`, `OpenGL_GLES3_FOUND`
  - `OPENGL_GLU_FOUND`, `OPENGL_XMESA_FOUND`
  - `OPENGL_INCLUDE_DIRS`, `OPENGL_EGL_INCLUDE_DIRS`, `OPENGL_LIBRARIES`
  - many cache entries for individual headers and libraries
- Internal control variables:
  - `OPENGL_USE_<COMPONENT>` flags synthesized from requested components
  - `_OpenGL_REQUIRED_VARS`
  - `OpenGL_GL_PREFERENCE`
  - `_OpenGL_EGL_IMPL`

## Control flow

1. Translate requested components into `OPENGL_USE_*` booleans.
2. Branch by platform:
   - Windows: seed `opengl32`/`glu32`.
   - Apple: search frameworks or X11-style libraries and headers.
   - Other systems: search headers and libraries for legacy GL, GLU, GLX, EGL, GLES2, GLES3, and optional Xmesa support.
3. On Linux-like systems, evaluate `OpenGL_GL_PREFERENCE` and policy `CMP0072` to decide between legacy `libGL` and GLVND-backed resolution.
4. Build the required-variable set dynamically because the needed combination depends on requested components and whether GLVND is available.
5. Finalize with `find_package_handle_standard_args(HANDLE_COMPONENTS)`.
6. If found, create imported targets:
   - direct imported libraries when absolute paths exist,
   - interface targets when only linker names are available,
   - synthetic `OpenGL::GL` from `OpenGL::OpenGL + OpenGL::GLX` when no legacy `libGL` is used.
7. Assemble `OPENGL_LIBRARIES` to mirror the legacy `OpenGL::GL` model and append GLU when available.

## Dependencies

- Includes `FindPackageHandleStandardArgs`.
- Uses platform heuristics, policy inspection, `file(GLOB)` for NVIDIA directories on Linux, and many `find_path`/`find_library` calls.
- Tied to host graphics packaging conventions rather than compiler probes.

## Integration points

- Downstream projects can link either portable legacy targets (`OpenGL::GL`, `OpenGL::GLU`) or explicit GLVND targets (`OpenGL::OpenGL`, `OpenGL::GLX`, `OpenGL::EGL`, `OpenGL::GLES2`, `OpenGL::GLES3`).
- Component selection materially changes discovery requirements and target graph construction.
- Policy `CMP0072` affects default legacy-vs-GLVND behavior when callers do not set `OpenGL_GL_PREFERENCE`.

## Risks

- The conditional required-variable logic is complex and easy to regress when adding new components or platform branches.
- `OPENGL_LIBRARIES` is documented as unreliable for EGL-based Linux targets, so downstream code using raw variables instead of imported targets can mislink.
- Linux behavior depends on whether GLVND and legacy libraries coexist, which is exactly the sort of environment where policy/default changes cause surprising results.
- There is no compile validation, so header/library mismatches are possible in heavily customized graphics stacks.

## Test/build signals

- Success is decided by the dynamically built required-variable set plus requested components.
- Per-component `_FOUND` variables provide the main semantic signal for target creation.
- The module's strongest build signal is the imported-target graph it emits, especially whether `OpenGL::GL` is backed by a real legacy library or synthesized from GLVND components.
