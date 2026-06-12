# Research: sources/gcc/config/warnings.m4

## Purpose
This file centralizes warning-flag discovery for both C and C++ compilers. It provides macros that filter candidate warning options down to the subset actually accepted, add near-pedantic bundles only when they work together, and decide whether `-Werror` should be enabled based on compiler family, version, or explicit user override.

## Important APIs/Data Structures
The file defines six public macros: `ACX_PROG_CC_WARNING_OPTS`, `ACX_PROG_CC_WARNING_ALMOST_PEDANTIC`, `ACX_PROG_CC_WARNINGS_ARE_ERRORS`, `ACX_PROG_CXX_WARNING_OPTS`, `ACX_PROG_CXX_WARNING_ALMOST_PEDANTIC`, and `ACX_PROG_CXX_WARNINGS_ARE_ERRORS`.
Each macro uses `m4_pushdef` to parameterize the output variable name, defaulting to `WARN_CFLAGS`, `WARN_CXXFLAGS`, `WARN_PEDANTIC`, or `WERROR`, and registers the chosen variable with `AC_SUBST`.
Probe results live in dynamically named cache variables such as `acx_cv_prog_cc_warning_$option`, `acx_cv_prog_cc_pedantic_<options>`, `acx_cv_prog_cc_gcc_<version>_or_newer`, and their C++ variants.
The macros rely on Autoconf language stack control with `AC_LANG_PUSH` and `AC_LANG_POP` to run C and C++ tests in the right mode.

## Control Flow
The warning-option selection macros iterate over each requested flag, normalize `-Wno-*` to the corresponding `-W*` form for probing, then compile an empty test program with only that option enabled. Supported options are appended to the substituted output variable in their original spelling.
The “almost pedantic” macros take a different approach: they check one combined compile using `-pedantic` plus the whole candidate set at once, and only append the bundle if the compiler is GCC or G++ and accepts the combination simultaneously. This avoids falsely enabling a set that passes individually but conflicts collectively.
The “warnings are errors” macros first parse `--enable-werror-always`. If the user enabled it, `-Werror` is appended unconditionally. Otherwise, unless the caller passed `manual`, they run a preprocessor version test comparing `__GNUC__`, `__GNUC_MINOR__`, and `__GNUC_PATCHLEVEL__` against the requested threshold and append `-Werror` only when the compiler is new enough.

## Dependencies
The C-side macros require `AC_PROG_CC`; the C++ side requires `AC_PROG_CXX`.
The file depends on substantial Autoconf and M4 functionality: `AC_SUBST`, `AC_CACHE_CHECK`, `AC_COMPILE_IFELSE`, `AC_PREPROC_IFELSE`, `AC_ARG_ENABLE`, `AS_IF`, `AS_VAR_PUSHDEF`, `AS_VAR_SET`, `AS_VAR_GET`, `m4_default`, `m4_expand_once`, and `m4_bpatsubst`.
The version-gating logic depends specifically on GNU compiler predefined macros, even though the initial compiler discovery itself is generic.

## Integration Points
This file is a configure-time policy engine for populating Makefile variables that later build rules consume as warning flags.
The output variables let GCC subprojects adopt strict diagnostics without hard-coding flags that may break older or non-GNU compilers.
The `--enable-werror-always` switch exposes a packager-facing control point that can force stricter builds even when version heuristics would normally suppress `-Werror`.

## Risks
Per-option compile probes use only empty programs, so they validate flag acceptance but not whether the flag behaves usefully on real code.
The shared cache naming uses the probed option string directly; unusual option spelling could stress cache-key portability, though the intended inputs are standard warning flags.
The GNU version check relies on preprocessor macros rather than vendor identity alone, so non-GNU compilers that mimic `__GNUC__` values may satisfy the threshold and receive `-Werror`.
The almost-pedantic logic is conservative for GCC/G++, but it does not attempt an equivalent bundle strategy for other compiler families.

## Test/Build Signals
Successful probes populate substituted variables such as `WARN_CFLAGS`, `WARN_CXXFLAGS`, `WARN_PEDANTIC`, and `WERROR` with space-separated flags.
Configure logs record cache checks for each candidate warning, the pedantic bundle, and version-threshold tests.
If `--enable-werror-always` is passed, `WERROR` becomes `-Werror` regardless of compiler version; otherwise it depends on the version or `manual` mode.
