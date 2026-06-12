# Research: sources/gcc/config/gettext.m4

## Purpose
`gettext.m4` is the main gettext integration layer. It decides whether GCC should use libc gettext, an external `libintl`, an included `intl` directory, or no NLS support at all.

## Important APIs/Data Structures
The central macro is `AM_GNU_GETTEXT`, assisted by `AM_GNU_GETTEXT_NEED`, `AM_GNU_GETTEXT_VERSION`, and `AM_GNU_GETTEXT_REQUIRE_VERSION`. Important state includes `gt_included_intl`, `gt_needs`, `gt_api_version`, `gt_func_gnugettext*_libc`, `gt_func_gnugettext*_libintl`, `gt_use_preinstalled_gnugettext`, and output variables such as `LIBINTL`, `LTLIBINTL`, `INTLLIBS`, `POSUB`, `BUILD_INCLUDED_LIBINTL`, and `USE_INCLUDED_LIBINTL`.

## Control Flow
The macro validates arguments, records required gettext capabilities like `ngettext` or format-string macro support, pulls in prerequisite macros for `po/`, `intl/`, prefix handling, iconv, macOS CoreFoundation, and NLS policy, then branches only if `USE_NLS=yes`. It probes first for suitable gettext symbols in libc, then in `libintl` with and without `libiconv`, decides whether a preinstalled implementation is good enough, otherwise points to the in-tree `intl` library, and finally defines `ENABLE_NLS`, `HAVE_GETTEXT`, and `HAVE_DCGETTEXT` when the chosen path supports them.

## Dependencies
This file is tightly coupled to the rest of the gettext/autoconf macro set: `AM_PO_SUBDIRS`, `AM_INTL_SUBDIR`, `AM_NLS`, `AC_LIB_PREPARE_PREFIX`, `AC_LIB_RPATH`, `AM_ICONV_LINKFLAGS_BODY`, and `gt_INTL_MACOSX`. It also depends on compile/link checks against libc, `libintl`, `libiconv`, and CoreFoundation.

## Integration Points
Generated substitutions drive both configure decisions and makefile link lines in GCC subdirectories that emit translated diagnostics. The `gt_needs` mechanism allows higher-level configure scripts to request stronger gettext capabilities without duplicating probe logic.

## Risks
This macro mixes policy and platform detection across many historical environments, so small toolchain changes can flip the chosen implementation path. Cross-compiling reduces confidence for some probes, `LIBINTL` rewriting can interact badly with user-supplied flags, and stale caches can preserve an invalid gettext choice.

## Test/Build Signals
Configure output shows whether gettext comes from libc, external `libintl`, or the included `intl` directory, and prints the resulting `LIBINTL` line. Positive build signals are populated `INTLLIBS` and `POSUB`; negative ones are `USE_NLS=no` or failure to satisfy required gettext API levels.
