# Research: sources/gcc/config/zstd.m4

## Purpose
This file adds optional support for zstd-compressed debug sections. It lets configure choose among disabled, auto-detected, and required zstd support based on `--with-zstd`, then records success through both substituted pkg-config outputs and a preprocessor define.

## Important APIs/Data Structures
The exported macro is `AC_ZSTD`.
It uses `AC_ARG_WITH(zstd, ...)` to populate `with_zstd`, defaulting to `auto`.
Feature detection is delegated to `PKG_CHECK_MODULES(ZSTD, [libzstd >= 1.4.0], ...)`, which typically fills `ZSTD_CFLAGS` and `ZSTD_LIBS` as package-configured build variables.
On success it defines `HAVE_ZSTD`; on required-but-missing configurations it calls `AC_MSG_ERROR`.

## Control Flow
The macro first resolves the `--with-zstd` mode. If the user selected `no`, the macro exits without probing for zstd at all.
For `auto` or `yes`, it runs `PKG_CHECK_MODULES` requiring `libzstd >= 1.4.0`. A successful pkg-config lookup defines `HAVE_ZSTD`.
If pkg-config lookup fails and the user explicitly requested `--with-zstd=yes`, configure aborts with an error explaining that `libzstd.pc` could not be found. In `auto` mode, failure is tolerated and zstd support remains disabled.

## Dependencies
This file depends on `AC_DEFUN`, `AC_ARG_WITH`, `AS_HELP_STRING`, `AS_IF`, `AC_DEFINE`, and `AC_MSG_ERROR`.
Its key external dependency is `PKG_CHECK_MODULES`, which in turn requires pkg-config infrastructure and a `libzstd.pc` file discoverable in the pkg-config search path.
The minimum accepted zstd version is encoded directly as `1.4.0`.

## Integration Points
`HAVE_ZSTD` is the configure-to-source signal for code paths that emit or consume zstd-compressed debug sections.
The `ZSTD_*` pkg-config outputs are the build-system integration point for compiler and linker flags, even though this file only names the module set and does not manipulate those variables directly.
The `auto` default keeps zstd as an opportunistic enhancement rather than a mandatory dependency, while `--with-zstd=yes` converts it into a hard build requirement.

## Risks
Detection relies entirely on pkg-config metadata rather than direct compile or link tests, so broken or missing `.pc` files can disable support even when the library is installed.
The macro treats the presence of `libzstd.pc` as authoritative and does not validate runtime behavior or specific APIs beyond version declaration.
Because `auto` mode fails open, a missing pkg-config setup may silently drop zstd support unless the build logs are reviewed.

## Test/Build Signals
Successful detection yields `HAVE_ZSTD 1` and the usual `PKG_CHECK_MODULES` substitutions for zstd compiler and linker flags.
Failure in `auto` mode leaves zstd disabled without aborting the build.
Failure in `yes` mode stops configure with the explicit `pkgconfig/libzstd.pc is not found` error path.
