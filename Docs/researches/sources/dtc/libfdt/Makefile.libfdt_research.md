# Research: sources/dtc/libfdt/Makefile.libfdt

## Purpose
This makefile fragment exposes the source list, output naming, and cleanup rules needed to embed `libfdt` into non-Meson build systems.

## Important APIs/Data Structures
- Variable sets such as `LIBFDT_SRCS`, `LIBFDT_OBJS`, `LIBFDT_INCLUDES`, `LIBFDT_so`, and `LIBFDT_LIB` are the main public surface.
- `libfdt_clean` is the only target defined in the fragment.

## Control Flow
There is no algorithmic control flow beyond variable expansion. The fragment defines the canonical `libfdt` compilation units, derives object names from the source list, and provides a cleanup recipe that removes generated objects and shared library artifacts under `$(LIBFDT_dir)`.

## Dependencies
The fragment assumes an outer build sets variables such as `SHAREDLIB_EXT`, `DTC_VERSION`, `STD_CLEANFILES`, `VECHO`, and `LIBFDT_dir`.

## Integration Points
This file is the compatibility layer for projects that do not consume `sources/dtc/libfdt/meson.build`. The listed source files must stay consistent with Meson or the two build paths will diverge.

## Risks
The fragment is explicitly not standalone, so missing outer variables will break consumers. The source list is duplicated relative to Meson, which creates a maintenance risk if a new compilation unit is added to one build system but not the other.

## Test/Build Signals
The main build signal is successful use by downstream make-based consumers. Inside this repository, Meson is the primary build path, so drift between the two manifests is the key thing to watch.
