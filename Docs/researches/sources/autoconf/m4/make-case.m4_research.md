# Research: sources/autoconf/m4/make-case.m4

## Purpose

`make-case.m4` detects whether the current `make` implementation treats target names case-sensitively, then exposes the result as an Automake conditional.

## Important APIs/data structures

- Public macro: `AC_PROG_MAKE_CASE_SENSITIVE`.
- Cache variable: `ac_cv_prog_make_${ac_make}_case`.
- Output conditional: `AM_CONDITIONAL([MAKE_CASE_SENSITIVE], ...)`.
- Temporary probe file: `conftest.make`.

## Control flow

The macro requires `AC_PROG_MAKE_SET`, creates a trivial makefile containing only `all:`, then invokes `${MAKE-make} -f conftest.make ALL`. If the uppercase target succeeds, make is effectively case-insensitive; otherwise it is case-sensitive. The result is cached, the temporary file is removed, and `MAKE_CASE_SENSITIVE` is defined for Automake conditionals.

## Dependencies

- Autoconf/Automake macros: `AC_DEFUN`, `AC_REQUIRE`, `AC_CACHE_CHECK`, `AM_CONDITIONAL`.
- Shell redirection and a working `make` executable.

## Integration points

- Intended for `configure.ac` when downstream `Makefile.am` logic must branch on case sensitivity.
- Integrates directly with Automake by defining a conditional rather than a plain substituted variable.

## Risks

- The probe assumes target-case behavior is the only relevant distinction; odd `make` wrappers or aliases could skew the result.
- It writes and deletes `conftest.make` in the working directory, so failures during cleanup can leave residue.
- The cache key includes `${ac_make}`, which is consistent with Autoconf style but can complicate manual debugging.

## Test/build signals

- The main signal is the cached check result printed during configure.
- Build integration is visible through the `MAKE_CASE_SENSITIVE` conditional, which can enable or disable Automake fragments in generated makefiles.
