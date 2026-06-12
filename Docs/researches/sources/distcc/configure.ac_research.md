# Research: sources/distcc/configure.ac

## Purpose
`configure.ac` is the authoritative Autoconf specification for distcc. It defines feature checks, optional components, compiler/linker flags, platform probes, and the generated outputs consumed by the build.

## Important APIs/Data Structures
- Core Autoconf macros: `AC_INIT`, `AC_CONFIG_HEADERS`, `AC_CANONICAL_HOST`, `AC_ARG_ENABLE`, `AC_ARG_WITH`, `AC_PROG_CC`, `AC_CHECK_HEADERS`, `AC_CHECK_FUNCS`, `AC_SEARCH_LIBS`, `PKG_CHECK_MODULES`, and `AC_CONFIG_FILES`.
- Feature toggles include pump mode, RFC2553 APIs, GNOME/GTK monitor builds, profiling, `-Werror`, Avahi zeroconf, and GSS-API auth.
- Substituted variables include `WERROR_CFLAGS`, `PYTHON_CFLAGS`, `GNOME_*`, `POPT_*`, `AUTH_*`, and zeroconf object lists.
- Generated outputs are `Makefile`, `lzo/.stamp-conf`, `pump`, and `src/config.h`.

## Control Flow
Configuration starts by canonicalizing the host and setting Linux/Android-specific flags. It parses user options, locates Python, GNOME/GTK packages, compiler characteristics, headers, types, functions, and libraries, and runs custom compile/link/run probes for tricky libc or socket behavior. Optional Avahi and GSS-API support append objects and flags only when found or requested. At the end it derives `native_compiler_triple`, defines config macros, configures output files, runs `AC_OUTPUT`, invokes `make showpaths`, and prints a final GPL/configured message.

## Dependencies
- Autoconf 2.71+, m4 macros, pkg-config, compiler and linker toolchain, Python, and optional Avahi/GSS libraries.
- `config.guess`/`config.sub` via canonical host processing.

## Integration Points
- Feeds values into `Makefile.in` substitutions and `src/config.h` feature macros.
- Determines whether the Python include-server build path is enabled through `AM_PATH_PYTHON`.
- Controls optional binaries and object lists used later by the hand-written makefile.

## Risks
- Contains a wide mix of portability probes, optional dependencies, and flag mutations; regressions can be highly platform-specific.
- Some probes use run tests, which are awkward for cross-compilation.
- Feature availability is often encoded through side effects on `CFLAGS`, `LIBS`, and object lists, making reasoning about final build state nontrivial.

## Test/Build Signals
Strong signals are successful `./autogen.sh`, `./configure`, sensible `showpaths` output, and generated `Makefile`/`src/config.h`. Downstream `make` and `make check` verify whether the chosen feature matrix actually compiles and links.
