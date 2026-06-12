# Research: sources/bison/build-aux/update-package-copyright-year

## Purpose
In-place Perl updater for `PACKAGE_COPYRIGHT_YEAR` macro definitions in `configure.ac`.

## Important APIs/Data Structures
Prominent macros/variables: `AC_DEFINE`, `AC_SUBST`.

## Control Flow
The file is largely declarative and is consumed directly by the surrounding build/test tooling rather than by a deep internal control flow.

## Dependencies
Executed as an in-place source-rewriting utility and therefore depends on predictable file syntax in the targeted inputs.

## Integration Points
Bison bootstrap/build infrastructure. Exposed integration symbols include `AC_DEFINE`, `AC_SUBST`.

## Risks
Risks are mostly operational: stale generated files, broken release packaging, drift in external tool assumptions, or scripts that silently stop updating the intended artifacts.

## Test/Build Signals
The file contains little embedded self-check logic; validation mainly comes from the higher-level build or release path that consumes it.
