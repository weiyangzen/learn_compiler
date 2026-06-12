# Research: sources/gcc/fixincludes/configure.ac

## Purpose
`sources/gcc/fixincludes/configure.ac` is the authoritative Autoconf input for the `fixincludes` subdirectory. It defines which host features the subcomponent probes, which configure options it exposes, and which output files are generated. It is the maintainable source from which `configure` is regenerated.

## Important APIs/Data Structures
- Core Autoconf macros define the configuration model: `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CONFIG_AUX_DIR`, `AC_CANONICAL_SYSTEM`, `AC_PROG_CC`, `AC_PROG_SED`, `AC_CONFIG_HEADERS`, `AC_CONFIG_FILES`, and `AC_OUTPUT`.
- GCC-specific M4 macros extend the base Autoconf API: `ACX_PROG_CC_WARNING_OPTS`, `ACX_PROG_CC_WARNING_ALMOST_PEDANTIC`, `ACX_PROG_CC_WARNINGS_ARE_ERRORS`, `ACX_NONCANONICAL_TARGET`, `GCC_AC_FUNC_MMAP_BLACKLIST`, and `GCC_BASE_VER`.
- Project variables substituted into outputs include `local_prefix`, `TARGET`, `PICFLAG`, `LD_PICFLAG`, and `MAINT`.
- Preprocessor definitions exported to compiled code include `SEPARATE_FIX_PROC`, `EXE_EXT`, `SED_PROGRAM`, and host-specific `exit`/`atexit` remaps.

## Control Flow
- Initialization identifies the package, anchors the source directory on `inclhack.def`, selects the auxiliary scripts directory, and loads libtool-related M4 definitions.
- Compiler setup happens early: canonical system triplets are resolved, the C compiler and `sed` are discovered, system extensions are enabled, and warning policy is established through GCC helper macros.
- User-facing configuration options are then processed. `--with-local-prefix` chooses the “local include” prefix and falls back to `/usr/local`. `--enable-twoprocess` overrides automatic selection of the one-process vs. two-process fix model. `--enable-host-pie` sets host PIE compilation/link flags.
- If `twoprocess` is selected, `SEPARATE_FIX_PROC` is defined so the C sources can compile the standalone fixer process entry point.
- A host case statement adds VAX BSD compatibility remaps for missing `atexit`.
- Header, function, and declaration checks populate portability macros for headers, unlocked stdio functions, and declarations such as `abort`, `asprintf`, `basename`, `errno`, `vasprintf`, and `memmem`.
- Additional compile-time capability checks cover `const` semantics and GCC’s mmap blacklist rules.
- Maintainer mode is handled as a configure option that toggles the `MAINT` substitution token used in makefile templates.
- The script finishes by computing GCC version path metadata, declaring the generated files, and emitting `Makefile`, `mkheaders.almost`, and `config.h`.

## Dependencies
- Depends on Autoconf/M4 and the GCC macro library made available via `../libtool.m4` and other project-wide `config/*.m4` definitions.
- Assumes the presence of `inclhack.def`, `mkheaders.in`, `Makefile.in`, and `config.h.in`-compatible templates in the subdirectory.
- Requires a working C compiler plus standard Autoconf probe utilities during regeneration and execution.
- Relies on GCC build-system conventions for noncanonical target naming and base version propagation.

## Integration Points
- Generates `configure`, which is the actual entry point used by GCC’s build system when configuring `fixincludes`.
- The `TARGET` and `SEPARATE_FIX_PROC` outputs directly affect how the fixer executable and scripts cooperate, especially in `fixfixes.c`.
- `SED_PROGRAM`, `EXE_EXT`, and header/function macros flow into `config.h` and then into compiled sources in this directory.
- The generated `Makefile` and `mkheaders.almost` integrate this subdirectory into the larger GCC build graph.

## Risks
- This file is the correct place for functional changes; editing generated `configure` instead would be non-durable.
- Option logic and host pattern matching are compact but high leverage. A mistaken case arm can change the process model or portability defines across whole platform families.
- Declaration checks such as `basename(char *)` and the unlocked-function macro expansion depend on precise Autoconf quoting; small M4 mistakes can generate broken probe code.
- The configure script’s correctness depends on external GCC M4 macros, so local reasoning can miss behavior hidden inside those macro definitions.

## Test/Build Signals
- `AC_CONFIG_HEADERS(config.h, [echo timestamp > stamp-h])` shows that a successful configure run is expected to refresh both `config.h` and its stamp file.
- `AC_CONFIG_FILES(Makefile mkheaders.almost:mkheaders.in)` is the explicit signal for generated make/build artifacts.
- The warning-policy macros indicate that maintainers expect the C sources in this directory to build cleanly under a relatively strict warning regime, with warnings-as-errors only enabled under manual control.
