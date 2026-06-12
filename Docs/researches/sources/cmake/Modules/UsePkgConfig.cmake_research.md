# Research: sources/cmake/Modules/UsePkgConfig.cmake

## Purpose
Provides the deprecated `PKGCONFIG()` macro, an older wrapper around the external `pkg-config` tool for retrieving include paths, library paths, linker flags, and compiler flags.

## Important APIs/Data Structures
- `find_program(PKGCONFIG_EXECUTABLE NAMES pkg-config)`.
- `macro(PKGCONFIG _package _include_DIR _link_DIR _link_FLAGS _cflags)`.
- Result variables are specified by name and reset at macro entry.

## Control Flow
- On inclusion, it finds `pkg-config` and marks the executable cache entry advanced.
- The macro warns that it is obsolete, clears the caller-provided output variables, then:
  - checks whether `pkg-config` exists,
  - probes package existence with `--exists`,
  - if found, fetches `includedir`, `libdir`, `--libs`, and `--cflags`,
  - normalizes newlines to spaces.
- If the package or tool is missing, it emits status warnings and leaves outputs empty.

## Dependencies
- External program `pkg-config`.
- `.pc` metadata for the requested package.

## Integration Points
- Intended as a configure-time dependency-discovery shim for older modules and projects.
- Superseded by `FindPkgConfig` and later `cmake_pkg_config`.

## Risks
- Macro-based output parameters rely on caller variable names and global scope.
- It exposes only coarse information and does not create imported targets.
- Tool absence and package absence are soft failures, which can defer errors until compile/link time.

## Test/Build Signals
- Status messages distinguish obsolete usage, missing tool, missing package, and successful resolution.
- The resolved variables themselves are the downstream signal.
