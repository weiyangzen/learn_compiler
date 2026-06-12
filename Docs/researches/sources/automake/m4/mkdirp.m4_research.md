# Research: sources/automake/m4/mkdirp.m4

## Purpose
`mkdirp.m4` provides a backward-compatibility wrapper around Autoconf's `AC_PROG_MKDIR_P`, preserving Automake's historical `$(mkdir_p)` variable while warning that the macro is obsolete.

## Important APIs/Data Structures
- Public macro: `AM_PROG_MKDIR_P`.
- Substituted variable: `mkdir_p`.
- It also emits an `AC_DIAGNOSE([obsolete], ...)` warning.

## Control Flow
- The macro requires `AC_PROG_MKDIR_P`.
- It diagnoses its own obsolescence, then initializes `mkdir_p` from `MKDIR_P`.
- If the resulting path is relative and contains a slash, it rewrites it relative to `$(top_builddir)` for broader `Makefile.in` compatibility.

## Dependencies
- Depends on Autoconf's `AC_PROG_MKDIR_P`.
- Uses shell case matching and `AC_SUBST`.
- Consumed by `m4/init.m4` for backward compatibility.

## Integration Points
- Lets older `Makefile.am` files keep using `$(mkdir_p)` while new code should prefer `$(MKDIR_P)`.
- Works alongside the legacy `sources/automake/lib/mkinstalldirs` helper conceptually, though newer builds prefer Autoconf's mkdir logic.
- Installed in the macro set via `m4/local.mk`.

## Risks
- Because it is deprecated, it may receive less attention while still affecting older packages.
- Relative-path rewriting must stay compatible with nonstandard generated makefiles that lack `MKDIR_P`.
- The warning text itself is part of the migration path and should remain accurate.

## Test/Build Signals
- Configure should emit the obsolescence diagnostic when this macro is used.
- Generated makefiles should still get a working `mkdir_p` substitution.
- Backward-compatibility projects are the main validation surface.
