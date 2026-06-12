# Research: sources/autoconf/lib/autoconf/c.m4

## Purpose
`c.m4` is Autoconf's main language-support and feature-probing library for C-family toolchains. It defines `AC_LANG` behavior for C, C++, Objective C, and Objective C++, discovers compilers and preprocessors, negotiates supported C standards, and implements many classic C feature tests plus OpenMP probing.

## Important APIs/Data Structures
Major public macros include `AC_LANG_DEFINE` specializations for `C`, `C++`, `Objective C`, and `Objective C++`; compiler/preprocessor discovery macros like `AC_PROG_CC`, `AC_PROG_CPP`, `AC_PROG_CXX`, `AC_PROG_CXXCPP`, `AC_PROG_OBJC`, `AC_PROG_OBJCPP`, `AC_PROG_OBJCXX`, and `AC_PROG_OBJCXXCPP`; language-test constructors such as `AC_LANG_PROGRAM(C)` and `AC_LANG_FUNC_LINK_TRY(C)`; standards negotiation macros `_AC_PROG_CC_STDC_EDITION` and `_AC_PROG_CC_STDC_EDITION_TRY`; feature tests such as `AC_C_BIGENDIAN`, `AC_C_INLINE`, `AC_C_RESTRICT`, `AC_C_VARARRAYS`, `AC_C_TYPEOF`, and `AC_OPENMP`; and many cached variables like `ac_cv_prog_cc_c23`, `ac_cv_c_bigendian`, `ac_cv_c_inline`, and `ac_cv_prog_c_openmp`.

## Control Flow
The file is organized in layers. First it registers language descriptors and test-program generators for the C-family languages, including compile/link command templates and source constructors. Next it handles compiler and preprocessor discovery, with each `AC_PROG_*` macro pushing the language, declaring environment variables, searching candidate tools, logging compiler versions, probing object/executable conventions, and caching usable flags. C standard support is then negotiated by assembling progressively richer test programs for C89, C99, C11, and C23, trying no extra flags first and then edition-specific option lists until the compiler accepts the program. The remainder is a collection of feature probes: some compile-time only (`inline`, `restrict`, `_Generic`, `typeof`, VLAs), some run/link assisted (`bigendian`, OpenMP), and some compatibility aliases for obsolete macro names.

## Dependencies
`c.m4` depends on Autoconf core facilities from `lang.m4`, `general.m4`, `autoheader.m4`, `autoscan.m4`, and `autoupdate.m4`, plus generic helpers like `AC_CACHE_CHECK`, `AC_REQUIRE`, `AC_COMPILE_IFELSE`, `AC_LINK_IFELSE`, `AC_RUN_IFELSE`, `AC_DEFINE`, `AC_SUBST`, and `AH_VERBATIM`. The OpenMP logic also depends on the active language dispatch and on a safe working directory free of `mp`/`penmp` files.

## Integration Points
This file is pulled in by `autoconf.m4`, so it underpins most configure-time compiler logic in downstream projects. Other subset files integrate with it directly: `a68.m4` reuses `_AC_ARG_VAR_LDFLAGS`, `erlang.m4` mirrors the same language-driver pattern, `autoscan.m4` annotations expose many of its macros to `autoscan`, and `autoheader.m4` receives header templates from macros like `AC_C_BIGENDIAN` and `AC_C_RESTRICT`.

## Risks
This is a compatibility-heavy file with many platform and compiler quirks encoded into tests, option lists, and fallback heuristics. False positives or negatives in standards detection can silently mutate `CC` by appending enabling flags. Some probes run compiled programs or grep produced binaries, so cross-compilation and unusual toolchains depend heavily on conservative fallbacks. The Objective C++ `-g` helper contains a suspicious variable name mismatch (`$ac_save_objcx_werror_flag` versus `objcxx`), which is a concrete maintenance hazard within this subset.

## Test/Build Signals
Key signals are cache variables recording discovered compilers, preprocessors, standards flags, and feature support; generated `confdefs.h` entries like `WORDS_BIGENDIAN`, `HAVE_C__GENERIC`, `restrict`, and `FLEXIBLE_ARRAY_MEMBER`; and configure log output showing compiler version probes, standard-edition option checks, runtime endianness tests, and OpenMP flag discovery outcomes.
