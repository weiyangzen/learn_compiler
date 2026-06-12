# Research: sources/cmake/Modules/FindX11.cmake

## Purpose
This module performs broad X11 discovery on Unix-like systems, covering the core X11 client library plus a large matrix of extension, toolkit, and XCB-related components. It is effectively a package family finder rather than a single-library probe.

## Important APIs/Data Structures
- Aggregate outputs: `X11_FOUND`, `X11_INCLUDE_DIR`, `X11_LIBRARIES`.
- Dozens of per-component `X11_<component>_FOUND`, include-path, and library variables.
- Imported targets such as `X11::X11`, `X11::Xext`, `X11::xcb`, `X11::Xft`, and many others.
- Compatibility aliases for older variable names.
- Extra dependency lists `X11_X_PRE_LIBS` and `X11_X_EXTRA_LIBS`.

## Control Flow
The module runs only on `UNIX`, temporarily disabling framework lookup to avoid macOS mis-detections. It searches a hardcoded set of common include and library roots, probes every supported header and library individually, derives per-component `FOUND` booleans, and assembles deduplicated include and library aggregates. After FPHSA validates the core X11 library and headers, the module performs additional autoconf-style checks for supporting system libs such as `nsl`, `socket`, `dnet`, `bsd`, and `ipc`, then constructs imported targets with transitive dependencies for every found component.

## Dependencies
- `FindPackageHandleStandardArgs`.
- `CheckFunctionExists.cmake` and `CheckLibraryExists.cmake`.
- Optional `Freetype` and `Fontconfig` for `Xft`.
- A conventional X11/XCB installation layout.

## Integration Points
Projects can request `find_package(X11 COMPONENTS ...)` and consume either aggregate variables or imported targets. Other find modules, such as FLTK’s, may include this module directly, which is why name-mismatch suppression is present.

## Risks
This file is large and stateful, with many compatibility aliases and platform assumptions. Because it mixes direct file probing with secondary system-library checks, partial installs can yield confusing success/failure patterns. Its hand-built imported target graph is also maintenance-sensitive as X11 ecosystems evolve.

## Test/Build Signals
Core success is gated by `find_package_handle_standard_args(X11 REQUIRED_VARS X11_X11_INCLUDE_PATH X11_X11_LIB HANDLE_COMPONENTS)`. Additional build signals include extension-specific header/library matches, Freetype/Fontconfig discovery for `Xft`, and the extra system libraries appended after `check_function_exists` / `check_library_exists` probes.
