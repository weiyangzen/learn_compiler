# Research: sources/bison/Makefile.am

## Purpose
Top-level Automake manifest that ties together the Bison subdirectories, generated artifacts, dist hooks, and maintenance targets.

## Important APIs/Data Structures
Prominent macros/variables: `AM_YFLAGS_WITH_LINES`, `AM_YFLAGS`, `AM_CFLAGS`, `AM_CPPFLAGS`, `AM_V_GEN`, `AUTOMAKE_OPTIONS`, `SUBDIRS`, `EXTRA_DIST`.

## Control Flow
The file is largely declarative and is consumed directly by the surrounding build/test tooling rather than by a deep internal control flow.

## Dependencies
The file has few explicit dependencies beyond the surrounding build/test harness that invokes it.

## Integration Points
Bison bootstrap/build infrastructure. Exposed integration symbols include `AM_YFLAGS_WITH_LINES`, `AM_YFLAGS`, `AM_CFLAGS`, `AM_CPPFLAGS`, `AM_V_GEN`, `AUTOMAKE_OPTIONS`. This file is the root include point for `build-aux/local.mk`, `data/local.mk`, `doc/local.mk`, `etc/local.mk`, `examples/local.mk`, `lib/local.mk`, `src/local.mk`, and `tests/local.mk`.

## Risks
Risks are mostly operational: stale generated files, broken release packaging, drift in external tool assumptions, or scripts that silently stop updating the intended artifacts. A failure here often means generated artifacts are missing from `DIST_COMMON` or the tarball cannot rebuild from its distributed state.

## Test/Build Signals
Content signal: validates generated files or diagnostics with targeted grep checks.
