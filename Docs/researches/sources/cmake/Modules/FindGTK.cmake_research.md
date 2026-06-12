# Research: sources/cmake/Modules/FindGTK.cmake

## Purpose
`FindGTK.cmake` is a legacy Unix-only finder for GTK 1.x, glib, and optional `gtkgl` support. Its job is to preserve compatibility for very old build scripts rather than model current GTK packaging.

## Important APIs/Data Structures
Key outputs are `GTK_FOUND`, `GTK_GL_FOUND`, `GTK_INCLUDE_DIR`, and `GTK_LIBRARIES`. Internal state is a collection of per-subsystem include/library variables such as `GTK_gtk_INCLUDE_PATH`, `GTK_glibconfig_INCLUDE_PATH`, `GTK_gtk_LIBRARY`, and `GTK_gtkgl_LIBRARY`.

## Control Flow
The module does nothing on non-Unix hosts. On Unix it searches for GTK, glib, and optional `gtkgl` headers and libraries in a set of hard-coded historic paths. If the required gtk/glib header and library pair is present, it assembles the public include path and library list, appending optional `gmodule`, `gthread`, and `Xi`. If both `gtkgl` header and library are found, it marks `GTK_GL_FOUND` and prepends GL support into the exported interface.

## Dependencies
There are no helper includes; all logic is direct `find_path` / `find_library`. The module assumes old GTK 1.2 filesystem layouts and X11-side library availability.

## Integration Points
The intended use is `find_package(GTK)` followed by manual wrapping into an interface target if a project wants target-based propagation. It predates standardized imported-target behavior.

## Risks
The search paths are strongly tied to obsolete layouts, so modern distributions are unlikely to satisfy them without compatibility packages. `GTK_FOUND` is only set inside a narrow success path and never normalized through `find_package_handle_standard_args`. Because the module is Unix-only, cross-platform projects relying on it can silently get no result on Windows.

## Test/Build Signals
Healthy signals are `GTK_FOUND` set to `"YES"`, populated `GTK_INCLUDE_DIR` and `GTK_LIBRARIES`, and optional `GTK_GL_FOUND`. Missing glib split-header layouts or absent `gtkgl` support are common failure modes in modern environments.
