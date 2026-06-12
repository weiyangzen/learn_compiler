# Research: sources/distcc/m4/pkg.m4

## Purpose
`pkg.m4` vendors the standard Autoconf macro set used to discover and query `pkg-config`. It lets distcc’s `configure.ac` test for `pkg-config`, probe dependency existence, and derive compiler/linker flags from package metadata during the configure phase.

## Important APIs/Data Structures
- Autoconf macros defined here:
  - `PKG_PROG_PKG_CONFIG([MIN-VERSION])`
  - `PKG_CHECK_EXISTS(MODULES, [ACTION-IF-FOUND], [ACTION-IF-NOT-FOUND])`
  - `_PKG_CONFIG([VARIABLE], [COMMAND], [MODULES])`
  - `_PKG_SHORT_ERRORS_SUPPORTED`
  - `PKG_CHECK_MODULES(VARIABLE-PREFIX, MODULES, [ACTION-IF-FOUND], [ACTION-IF-NOT-FOUND])`
- Important shell/cache variables:
  - `PKG_CONFIG`
  - `pkg_cv_<var>`
  - `<PREFIX>_CFLAGS`
  - `<PREFIX>_LIBS`
  - `<PREFIX>_PKG_ERRORS`
  - `pkg_failed`

## Control Flow
- `PKG_PROG_PKG_CONFIG` first protects the macro namespace, allows `PKG_CONFIG` overrides through `AC_ARG_VAR`, and uses `AC_PATH_TOOL` to find the executable if the environment did not already set it. If found, it checks the executable’s minimum supported version.
- `PKG_CHECK_EXISTS` requires the discovery macro above and runs `pkg-config --exists --print-errors` for the requested module expression, branching into caller-supplied success or failure actions.
- `_PKG_CONFIG` is the internal helper that resolves either `cflags` or `libs` for a module set, honoring environment overrides before calling `pkg-config`.
- `_PKG_SHORT_ERRORS_SUPPORTED` probes whether the installed `pkg-config` supports `--short-errors`.
- `PKG_CHECK_MODULES` combines the helpers: it registers overridable `<PREFIX>_CFLAGS` and `<PREFIX>_LIBS`, queries `pkg-config`, stores results in shell variables, and either emits a detailed configure-time failure message or executes caller-provided success/failure hooks.

## Dependencies
- Requires Autoconf/M4 primitives such as `AC_DEFUN`, `AC_REQUIRE`, `AC_ARG_VAR`, `AC_PATH_TOOL`, `AC_MSG_*`, `AC_RUN_LOG`, and `m4_ifval`.
- Depends at configure runtime on the external `pkg-config` tool being installed and sufficiently new.

## Integration Points
- Intended to be included by distcc’s Autotools build system so `configure.ac` can use `PKG_CHECK_MODULES` rather than hard-coding include/library paths.
- The macros export standard `*_CFLAGS` and `*_LIBS` variables that later feed generated `Makefile`s and compile/link commands.
- Because this is vendored, distcc’s bootstrap flow does not need a system copy of `pkg.m4` in the macro search path.

## Risks
- Configure behavior depends on the host `pkg-config` version and package metadata quality; incorrect `.pc` files can silently inject wrong compiler or linker flags.
- Error handling mixes shell variables and M4 expansion, so careless local edits can easily produce broken generated `configure` scripts.
- This file is a copied upstream macro bundle; local divergence may make future Autotools refreshes harder or reintroduce already-fixed macro bugs.

## Test/Build Signals
- Successful `autoconf`/`autoreconf` processing of `configure.ac` that references these macros is the immediate build signal.
- During `./configure`, visible `checking for ...` messages and populated `*_CFLAGS`/`*_LIBS` variables confirm the macros are functioning.
- Clear `AC_MSG_ERROR`/`AC_MSG_FAILURE` output on missing dependencies is an intended signal path, not an implementation bug.
