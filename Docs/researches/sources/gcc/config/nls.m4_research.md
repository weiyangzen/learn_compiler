# Research: sources/gcc/config/nls.m4

## Purpose
`nls.m4` provides the basic `--enable-nls` policy switch and a helper for locating or synthesizing `mkinstalldirs`.

## Important APIs/Data Structures
The file defines `AM_NLS` and `AM_MKINSTALLDIRS`. `AM_NLS` controls `USE_NLS`, while `AM_MKINSTALLDIRS` computes and substitutes `MKINSTALLDIRS`.

## Control Flow
`AM_NLS` parses `--enable-nls`, defaulting to enabled localization support, and exports the boolean-ish `USE_NLS` value. `AM_MKINSTALLDIRS` chooses an install-directory helper path relative to `top_builddir`/`top_srcdir` and substitutes it for makefile use.

## Dependencies
The macros depend on standard configure variables and on the source tree containing the expected `mkinstalldirs` helper.

## Integration Points
Gettext-related macros require `AM_NLS` before deciding whether to probe for catalogs and translation tools. `MKINSTALLDIRS` is consumed by generated makefiles that create install destinations.

## Risks
The logic is intentionally simple, so it does not validate the helper script beyond path construction. A missing `mkinstalldirs` will surface later during build or install.

## Test/Build Signals
The direct signals are the `USE_NLS` substitution and the computed `MKINSTALLDIRS` path. NLS-disabled builds should bypass most gettext work downstream.
