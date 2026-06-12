# Research: sources/gcc/libcc1/configure.ac

## Purpose
This Autoconf input defines how `libcc1` is configured before build generation. It decides whether the GDB-facing compiler plugin support can be built on the host, computes GCC-version-derived install paths, and emits the `Makefile` plus the generated `cc1plugin-config.h`.

## Important APIs/Data Structures
- Autoconf entrypoints and generators: `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CONFIG_HEADER`, `AC_CONFIG_FILES`, `AC_OUTPUT`.
- GCC-specific macros: `ACX_NONCANONICAL_TARGET`, `GCC_TOPLEV_SUBDIRS`, `GCC_CET_HOST_FLAGS`, `GCC_ENABLE_PLUGINS`, `GCC_BASE_VER`.
- Exported configure substitutions: `visibility`, `CET_HOST_FLAGS`, `gcc_version`, `WARN_FLAGS`, `libsuffix`.
- Build gating state: `enable_plugin`, `darwin_dynamic_lookup`, cached `libcc1_cv_lib_sockets`.

## Control Flow
1. Initializes an Autoconf project rooted at `libcc1.cc` and enables canonical host/target detection plus system extensions.
2. Detects compiler, linker, and host features, including hidden-symbol support, CET flags, `basename` declarations, and socket-related libraries.
3. Reads GCC versioning from `../gcc/BASE-VER`, optionally truncating to major version when requested.
4. Enables plugin support only if GCC plugin support and required system calls (`socketpair`, `select`, `fork`) are available.
5. Emits `Makefile` and `cc1plugin-config.h`; consumers then compile the C/C++ bridge and plugin shared objects using those settings.

## Dependencies
- Requires GCC toplevel `m4` infrastructure and `../gcc/BASE-VER`.
- Depends on Autoconf, Automake, Libtool, and GCC-local helper macros not defined in this file.
- Probes system networking libraries because libcc1’s runtime transport uses sockets and pipes.

## Integration Points
- Drives compilation options used by `connection.cc`, `marshall.cc`, and the plugin/shared-library entrypoints.
- Determines whether the plugin-side code in `libcc1plugin.cc`/`libcp1plugin.cc` is built at all.
- Supplies `cc1plugin-config.h`, which is included by most libcc1 implementation files.

## Risks
- Feature detection is conservative: a missing `socketpair`, `select`, or `fork` disables plugin builds entirely.
- Version and path derivation depend on neighboring GCC tree layout; moving `libcc1` out of that structure can break configuration.
- Socket library probing is platform-specific and can fail subtly on unusual Unix variants.

## Test/Build Signals
- Strong build signal: successful `configure` must produce `Makefile` and `cc1plugin-config.h`.
- Runtime transport prerequisites are validated here, so plugin availability problems often start in this file’s feature tests.
- `AM_CONDITIONAL(ENABLE_PLUGIN, ...)` is the main signal for whether downstream plugin targets exist.
