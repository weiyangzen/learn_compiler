# Research: sources/dtc/libfdt/meson.build

## Purpose
This Meson file defines how `libfdt` is built, linked, installed, and exported as a dependency inside and outside the DTC project.

## Important APIs/Data Structures
- `sources = files(...)` is the canonical Meson source manifest for the library.
- `version_script` and `link_args` implement symbol export control and no-undefined enforcement where the linker supports it.
- `library('fdt', ...)` creates the `libfdt` target.
- `declare_dependency()` plus `meson.override_dependency('libfdt', ...)` expose the library to subprojects and sibling targets.

## Control Flow
The script probes linker support for version-script and no-undefined arguments, falls back for macOS-style linkers, builds the library, then conditionally installs headers and pkg-config metadata unless `wheel_only` is set.

## Dependencies
It depends on the top-level project context for the compiler object `cc`, project version, and the `wheel_only` option. It also depends on `version.lds` for symbol-versioning support when available.

## Integration Points
This file is invoked from `sources/dtc/meson.build` via `subdir('libfdt')`. Its `libfdt_dep` object is then reused by the command-line tools and Python extension build.

## Risks
Linker capability probing is platform-sensitive, so portability issues can show up here first. The source list must stay synchronized with non-Meson manifests like `Makefile.libfdt`.

## Test/Build Signals
A successful Meson configure/build demonstrates that the selected linker flags and install logic work on the current platform. Pkg-config generation and header installation are explicit build outputs when not in wheel-only mode.
