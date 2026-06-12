# Research: sources/autoconf/lib/autoconf/programs.m4

## Purpose
This file is Autoconf’s program and tool discovery layer. It implements the generic “find an executable in `PATH`” macros, cross-prefixed tool lookup, feature-qualified searches for utilities like `grep` and `sed`, and many of the standard program probes used by generated configure scripts.

## Important APIs/data structures
- `_AC_CHECK_PROG`, `AC_CHECK_PROG`, and `AC_CHECK_PROGS` locate named programs and cache results in `ac_cv_prog_*`.
- `_AC_PATH_PROG`, `AC_PATH_PROG`, and `AC_PATH_PROGS` resolve full executable paths and cache them in `ac_cv_path_*`.
- `AC_PATH_TOOL`, `AC_CHECK_TOOL`, `AC_CHECK_TOOLS`, `AC_PATH_TARGET_TOOL`, `AC_CHECK_TARGET_TOOL`, and `AC_CHECK_TARGET_TOOLS` extend lookup to host- or target-prefixed toolchains and warn about unprefixed fallbacks.
- `_AC_PATH_PROGS_FEATURE_CHECK`, `AC_PATH_PROGS_FEATURE_CHECK`, `_AC_FEATURE_CHECK_LENGTH`, and `_AC_PATH_PROG_FLAVOR_GNU` support capability-driven searches for programs whose name alone is not enough.
- Higher-level probes include `AC_PROG_AR`, `AC_PROG_AWK`, `AC_PROG_GREP`, `AC_PROG_EGREP`, `AC_PROG_FGREP`, `AC_PROG_INSTALL`, `AC_PROG_MKDIR_P`, `AC_PROG_LEX`, `AC_PROG_LN_S`, `AC_PROG_MAKE_SET`, `AC_PROG_RANLIB`, `AC_PROG_SED`, and `AC_PROG_YACC`.

## Control flow
The generic entry points start by checking whether the caller already set the target variable. If not, they iterate through candidate program names and `PATH` directories, cache the first acceptable result, emit status messages, and optionally `AC_SUBST` the chosen value.

Cross-tool probes add an extra branch: they try a host- or target-prefixed executable first, then optionally fall back to an unprefixed name while warning that a cross build is relying on native-looking tools. The `*_TOOLS` variants repeat this logic across a list of candidates until one succeeds.

The feature-search layer is used for utilities with portability traps. `AC_PROG_GREP`, `AC_PROG_SED`, and related macros do not merely find an executable named `grep` or `sed`; they repeatedly run test commands against growing inputs to reject implementations that truncate long lines, mishandle multiple `-e` options, or otherwise lack required behavior. More specialized probes such as `AC_PROG_INSTALL`, `AC_PROG_MKDIR_P`, and `AC_PROG_LEX` perform multi-step validation and populate several downstream variables.

## Dependencies
- Core Autoconf shell and cache helpers including `AC_CACHE_VAL`, `AC_MSG_*`, `AC_SUBST`, `AS_IF`, `AS_CASE`, and variable indirection helpers.
- Canonical target information from `AC_CANONICAL_TARGET` for target-tool discovery.
- Auxiliary scripts such as `install-sh`, requested through `AC_REQUIRE_AUX_FILE`.
- External dependence on filesystem `PATH`, shell execution, and the behavior of candidate utilities.

## Integration points
- Widely used by `configure.ac` files to discover compilers, binutils, text-processing tools, install helpers, and generators.
- Exports variables like `AR`, `AWK`, `GREP`, `SED`, `INSTALL`, `MKDIR_P`, `LEX`, `LEXLIB`, `LN_S`, `RANLIB`, and `YACC` for later configure logic and generated build files.
- Supplies compatible tooling results that other Autoconf modules depend on, such as `lang.m4` compiler setup or `status.m4` directory creation logic.

## Risks
- PATH-based discovery is inherently environment-sensitive; user overrides, wrappers, or vendor utilities with partial compatibility can change outcomes substantially.
- Capability probes for `grep`, `sed`, `lex`, and install utilities contain a lot of historical portability logic and are easy to regress when simplified.
- Cross-tool fallbacks are useful but risky, since an unprefixed tool may accidentally target the build machine rather than the intended host or target.

## Test/build signals
- Successful probes populate cached `ac_cv_prog_*` or `ac_cv_path_*` values and substitute the corresponding public variables.
- Capability-driven probes validate behavior by actually running candidate utilities on generated inputs; acceptance is a stronger signal than name-based discovery.
- Failures surface as `no` results, explicit `AC_MSG_ERROR` for missing acceptable tools, or warnings when a tool is found but important companion behavior, such as `yywrap` support in lex, is absent.
