# Research: sources/flex/configure.ac

## Purpose
This Autoconf input is the authoritative build-configuration specification for flex. It declares package metadata, required tools, feature checks, optional build modes, gettext integration, bootstrap behavior, and the generated Makefiles/config headers.

## Important APIs/data structures
- Core package declaration: `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CONFIG_HEADERS`, `LT_INIT`, `AM_INIT_AUTOMAKE`.
- Tool checks include Bison, lex, C/C++ compilers, build compiler via `AX_PROG_CC_FOR_BUILD`, help2man, texi2dvi, m4, and indent.
- Feature toggles: `--disable-libfl`, `--disable-bootstrap`, `--enable-warnings`.
- Output list covers top-level, `src`, `examples`, `tools`, `tests`, `doc`, and `po`.

## Control flow
- Initializes Autotools and gettext infrastructure.
- Detects host/build compiler arrangements, including cross-build bootstrap support.
- Checks required headers and functions, warns or errors when prerequisites are missing.
- Defines Automake conditionals like `ENABLE_LIBFL`, `ENABLE_BOOTSTRAP`, `CROSS`, and `HAVE_BISON`.
- Emits configured Makefiles and headers via `AC_OUTPUT`.

## Dependencies
- Depends on Autoconf, Automake, libtool, gettext, and the vendored `ax_prog_cc_for_build.m4` macro.
- Depends on many system headers/libraries such as `pthread`, `m`, regex, locale, and stdbool support.

## Integration points
- Drives `src/Makefile.am` cross-bootstrap logic and optional `libfl` build.
- Nightly automation edits the `AC_INIT` version string directly.
- CI and local bootstrap both flow through this file after `autogen.sh`.

## Risks
- Tool-version and macro-version drift can break regeneration.
- Cross-compilation logic is intricate and relies on external macro behavior and fallback warnings.
- Some sed-based automation assumes the `AC_INIT` formatting remains stable.

## Test/build signals
- The large number of explicit checks indicates a portability-focused project.
- Generating `src/config_for_build.h` only for cross builds highlights that bootstrap determinism is an actively managed concern.
