# Research: sources/automake/PLANS/obsolete-removed/am-prog-mkdir-p.txt

## Purpose
This plan note records why the deprecated `AM_PROG_MKDIR_P` macro was not removed despite earlier deprecation and removal attempts.

## Important APIs/data structures
- The main subject is the compatibility surface around `AM_PROG_MKDIR_P`, `AC_PROG_MKDIR_P`, `@mkdir_p@`, and `$(mkdir_p)`.
- The file is structured as historical change notes tied to Automake and Gettext versions rather than executable APIs.

## Control flow
The narrative walks through three phases: planned removal in Automake 1.13, restoration because contemporary Gettext still emitted the macro, renewed removal in 1.14 after Gettext 0.18.2 improved, and final reinstatement after `autopoint` was shown to copy older Gettext macro files based on `AM_GNU_GETTEXT_VERSION`. The conclusion is permanent compatibility via aliasing plus an obsolete-category warning.

## Dependencies
- Depends conceptually on Autoconf, Gettext, and `autopoint` behavior.
- Tied to Automake's obsolete-warning channel and macro alias layer.

## Integration points
This note explains why Automake's compatibility layer must keep supporting a macro that upstream code generators can still inject indirectly. It informs maintenance decisions in macro definition files and warning policy.

## Risks
- Removing the alias would break projects whose checked-in or `autopoint`-copied gettext support files still mention `AM_PROG_MKDIR_P`.
- The plan highlights an indirect dependency hazard: tool version upgrades are insufficient if generated support files are pegged to older macro data.

## Test/build signals
- The note points to real-world failures caused by obsolete macro expansion, so successful bootstrap/configure for gettext-using packages is the practical signal.
- It also implies that warnings should remain non-fatal in the obsolete category for this compatibility path.
