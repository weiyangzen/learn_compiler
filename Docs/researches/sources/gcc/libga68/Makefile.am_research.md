# Research: sources/gcc/libga68/Makefile.am

## Purpose
Authoritative Automake input for building and installing `libga68`, the GCC-side Algol 68 support library, including multilib propagation, symbol-versioning options, and rules for compiling `.a68` sources through libtool.

## Important APIs/Data Structures
- `AUTOMAKE_OPTIONS`, `ACLOCAL_AMFLAGS`: baseline Automake configuration for the directory.
- `AM_MAKEFLAGS` / `FLAGS_TO_PASS`: propagate top-level GCC build variables into recursive or multilib builds.
- `libga68_la_SOURCES`, `libga68_la_CFLAGS`, `libga68_la_LDFLAGS`, `libga68_la_LIBADD`: primary libtool library definition.
- `LTA68COMPILE`, `.a68.o`, `.a68.lo`: rules that compile Algol 68 sources into ordinary or libtool objects.
- `standard.a68 : standard.a68.in`: generated source rule based on `sppp.awk`.

## Control Flow
1. Set up Automake variables, GCC directory paths, multilib propagation variables, and optional Darwin/symbol-versioning link flags.
2. Declare the libtool library inputs, dependencies, installation targets, and generated source artifacts.
3. Provide explicit suffix rules for Algol 68 compilation, include target-specific overrides, and then pull in the shared GCC multilib rules.

## Dependencies
- Depends on Automake, Libtool, GCC top-level build variables, and the Algol 68 compiler/toolchain variables supplied by configure.
- References generated or sibling inputs such as `libtool-version`, `ga68.map`, `sppp.awk`, and `multilib.am`.
- Interacts with optional Boehm GC support through `LIBGA68_BOEHM_GC_*` variables.

## Integration Points
- Defines how `libga68` plugs into the larger GCC multilib build and installation layout.
- Bridges C sources and Algol 68 sources into one libtool-managed library.
- Feeds `autoreconf`/Automake to generate the concrete `Makefile.in` used by configure builds.

## Risks
- Because it propagates many top-level GCC variables manually, drift between this file and the parent build system can break multilib or cross builds.
- Symbol-versioning logic has separate GNU and Sun paths plus a disabled path, so linker-flag mistakes can be target-specific.
- The generated-source and custom suffix rules mean build failures may come from the Algol 68 toolchain as well as C compilation.

## Test/Build Signals
- No local DejaGNU directive is present; behavior is inherited from included test logic or the surrounding build system.
- Contains the comment telling maintainers to rerun `autoreconf2.69` after changes, which is the clearest local build-maintenance signal.
