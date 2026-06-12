# Research: sources/automake/PLANS/obsolete-removed/configure.in.txt

## Purpose
This planning note explains the delayed removal of `configure.in` support and ties that removal to Automake 2.0's anticipated Autoconf baseline.

## Important APIs/data structures
- The key interface is filename discovery for Autoconf input: `configure.ac` versus `configure.in`.
- The note is organized into version milestones: planned 1.13 behavior and deferred 2.0 behavior.

## Control flow
The text states that Automake already warns on `configure.in`, had planned to reject it in 1.13, then deferred actual removal because released Autoconf had not yet deprecated it. The intended final step is to require Autoconf 2.70 in Automake 2.0 and drop support once Autoconf itself deprecates the legacy filename.

## Dependencies
- Depends on Autoconf release cadence and deprecation behavior.
- Related directly to filename detection logic implemented in `lib/Automake/Configure_ac.pm`.

## Integration points
This plan provides rationale for Automake's configure-file lookup code and warning policy. It helps explain why Automake can warn immediately while still resolving legacy filenames for compatibility.

## Risks
- Rejecting `configure.in` too early would break older projects before Autoconf ecosystem pressure exists to rename the file.
- Keeping support indefinitely preserves compatibility but prolongs legacy branching in configure-file discovery code.

## Test/build signals
- The operative signals are whether `configure.in` triggers a warning instead of a hard failure in current releases and whether dual-file cases are handled deterministically.
- Future removal would need configure-file discovery tests aligned with the new minimum Autoconf version.
