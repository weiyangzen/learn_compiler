# Research: sources/dtc/Makefile

## Purpose
Implements the top-level legacy GNU make build for dtc, libfdt, and the bundled utility programs. It also handles version stamping, optional feature detection, install targets, and dependency-file inclusion.

## Important APIs/Data Structures
- Version variables: `DTC_VERSION`, `LOCAL_VERSION`, `CONFIG_LOCALVERSION`, and generated `version_gen.h`.
- Build composition imports `Makefile.convert-dtsv0`, `Makefile.dtc`, `Makefile.utils`, and `libfdt/Makefile.libfdt`.
- Main binaries: `convert-dtsv0`, `dtc`, `fdtdump`, `fdtget`, `fdtput`, and `fdtoverlay`.
- Feature toggles: `ASSUME_MASK`, `NO_VALGRIND`, `NO_YAML`, `STATIC_BUILD`, and host-OS-specific shared library settings.
- Install targets: `install-bin`, `install-lib`, `install-includes`, and aggregate `install`.

## Control Flow
- Emits an upfront warning that make is deprecated in favor of Meson.
- Detects compiler capabilities and optional dependencies through shell probes and `pkg-config`.
- Includes subordinate make fragments to populate source/object lists.
- Builds libfdt first or links it statically depending on `STATIC_BUILD`.
- Generates dependency includes for all object lists and preserves lexer/parser outputs as secondary targets.
- Supports installation and source-tarball generation via `dist`.

## Dependencies
- GNU make, C compiler, `pkg-config`, `bison`, `flex`, `swig`, optional `yaml-0.1`, and optional valgrind headers.
- Depends on the source/object lists declared in the companion make fragments.

## Integration Points
- `Makefile.dtc`, `Makefile.convert-dtsv0`, and `Makefile.utils` are the per-program source manifests consumed here.
- CI files invoke `make` and `make check`, so this file remains an active compatibility path even though Meson is preferred.

## Risks
- Extensive shell probing makes behavior sensitive to environment and toolchain differences.
- The feature-detection logic and library flags are duplicated conceptually with Meson, so maintenance drift is a real risk.
- `NO_YAML` and valgrind detection are compile-time environment dependent, which changes the binary feature set silently.

## Test/Build Signals
- Directly referenced by CI jobs running `make` and `make check`.
- The deprecation warning is itself a signal that the file is maintained for compatibility rather than being the future-primary build path.
