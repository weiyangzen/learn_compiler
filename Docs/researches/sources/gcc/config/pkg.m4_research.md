# Research: sources/gcc/config/pkg.m4

## Purpose
`pkg.m4` imports the standard pkg-config macro suite so configure scripts can discover external packages and consume their compiler and linker flags.

## Important APIs/Data Structures
The major macros are `PKG_PREREQ`, `PKG_PROG_PKG_CONFIG`, `PKG_CHECK_EXISTS`, `_PKG_SHORT_ERRORS_SUPPORTED`, `PKG_CHECK_MODULES`, `PKG_CHECK_MODULES_STATIC`, `PKG_INSTALLDIR`, `PKG_NOARCH_INSTALLDIR`, and `PKG_CHECK_VAR`. Important variables include `PKG_CONFIG`, `PKG_CONFIG_PATH`, `PKG_CONFIG_LIBDIR`, `<PREFIX>_CFLAGS`, `<PREFIX>_LIBS`, and `<PREFIX>_PKG_ERRORS`.

## Control Flow
`PKG_PREREQ` validates the macro file version at autoreconf time. `PKG_PROG_PKG_CONFIG` locates a suitable `pkg-config` binary and enforces a minimum tool version. `PKG_CHECK_EXISTS` and `PKG_CHECK_MODULES` then query module presence and retrieve cflags/libs, with `PKG_CHECK_MODULES` additionally link-testing the resulting library flags and producing detailed short or full error output. The static variant temporarily appends `--static`, while install-dir and variable helpers expose pkg-config metadata or canonical `.pc` destinations.

## Dependencies
The file depends on an external `pkg-config` executable and on package metadata files being visible through its search path. It also uses `AC_TRY_LINK` to reject unusable link flags even when pkg-config itself succeeds.

## Integration Points
Any GCC adjunct configure logic that needs third-party packages can call into this macro suite instead of hand-parsing `.pc` files. The standard variable names make downstream Makefile integration straightforward.

## Risks
pkg-config success does not guarantee runtime compatibility, only that a link test passed in the configure environment. User overrides of `<PREFIX>_CFLAGS` and `<PREFIX>_LIBS` can also bypass package metadata entirely, shifting correctness to manual input.

## Test/Build Signals
Configure output shows whether pkg-config was found, whether it meets a minimum version, and whether specific module sets are available. Failure messages are intentionally verbose and usually identify missing `.pc` metadata or unresolved transitive libraries.
