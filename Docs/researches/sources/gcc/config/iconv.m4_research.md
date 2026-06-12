# Research: sources/gcc/config/iconv.m4

## Purpose
`iconv.m4` discovers whether iconv is available, whether it needs a separate `libiconv`, whether the implementation is operational, and whether the function signature uses `const` input pointers.

## Important APIs/Data Structures
The file defines `AM_ICONV_LINKFLAGS_BODY`, `AM_ICONV_LINK`, and one-shot wrapper `AM_ICONV`. Important variables are `LIBICONV`, `LTLIBICONV`, `INCICONV`, `am_cv_func_iconv`, `am_cv_func_iconv_works`, `gl_cv_iconv_nonconst`, and the emitted defines `HAVE_ICONV` and `ICONV_CONST`.

## Control Flow
The linkflags helper prepares prefix and rpath search state. `AM_ICONV_LINK` then tries to link `iconv` first without extra libraries and then with `$LIBICONV`, caches success, optionally runs a runtime conversion test to reject broken implementations, and clears the library variables if no usable iconv exists. `AM_ICONV` wraps that result with a compile-time signature check and sets `ICONV_CONST` appropriately, optionally chaining into gnulib defaults when `gl_ICONV_H_DEFAULTS` is present.

## Dependencies
This file depends on `AC_LIB_PREPARE_PREFIX`, `AC_LIB_RPATH`, `AC_CANONICAL_HOST`, lib-link helpers, and sometimes gnulib iconv header defaults. It uses compile, link, and run probes, so cross-compilation affects confidence in the functional test path.

## Integration Points
The resulting library and preprocessor variables feed gettext and any other code that needs encoding conversion support. Because gettext can depend on iconv indirectly, this macro is part of the transitive NLS decision tree.

## Risks
Runtime testing is inherently weaker under cross builds and may fall back to guesses. The file also carries substantial historical compatibility logic, so odd combinations of system `iconv` and external `libiconv` can be misdetected or over-linked.

## Test/Build Signals
Configure should report checks for `iconv`, `working iconv`, and iconv’s POSIX signature. Healthy outcomes set `HAVE_ICONV`, expose a sane `LIBICONV`, and avoid later link failures in gettext-enabled builds.
