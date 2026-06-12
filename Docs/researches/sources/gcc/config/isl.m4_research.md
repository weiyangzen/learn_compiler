# Research: sources/gcc/config/isl.m4

## Purpose
`isl.m4` manages detection and policy for the Integer Set Library (ISL), which GCC uses for Graphite loop optimizations.

## Important APIs/Data Structures
It defines `ISL_INIT_FLAGS`, `ISL_REQUESTED`, `ISL_CHECK_VERSION`, and `ISL_IF_FAILED`. Important variables are `isllibs`, `islinc`, `ENABLE_ISL_CHECK`, `gcc_cv_isl`, `graphite_requested`, and user-facing options `--with-isl`, `--with-isl-include`, `--with-isl-lib`, and `--disable-isl-version-check`.

## Control Flow
`ISL_INIT_FLAGS` interprets user options, initializes include and library search flags, and falls back to in-tree `srcdir/isl` sources when available, disabling version checks in that case. `ISL_REQUESTED` determines whether the user explicitly asked for ISL. `ISL_CHECK_VERSION` temporarily amends `CFLAGS`, `LDFLAGS`, and `LIBS`, then links against `isl/schedule.h` by calling `isl_options_set_schedule_serialize_sccs` to require ISL 0.15 or later. `ISL_IF_FAILED` clears flags on version failure and triggers caller-supplied error handling only when Graphite support was actually requested.

## Dependencies
This macro depends on ISL headers and libraries, GMP linkage, and optionally an in-tree ISL source directory. It assumes Graphite integration uses a feature introduced in ISL 0.15 as the version discriminator.

## Integration Points
Top-level GCC configure logic uses these macros to decide whether Graphite can be enabled and how to pass include and link flags into later makefiles and sub-configures.

## Risks
The in-tree fallback suppresses version checks before ISL is built, so failures may move later into the build. The version probe is a symbol-based compatibility test, which is better than parsing a version string but still tied to one API choice.

## Test/Build Signals
Useful signals are the warning about in-tree ISL, the `checking for isl 0.15 or later` result, and whether `isllibs`/`islinc` remain populated. An explicit Graphite request with empty ISL flags should be treated as a hard configuration problem.
