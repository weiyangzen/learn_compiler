# Research: sources/gcc/gcc/config/pa/pa-hpux1131.h

## Purpose
This header specializes the PA HP-UX configuration for HP-UX 11.31. It marks both 11.11 and 11.31 capability flags and broadens startup-object selection to include UNIX 2003 as the default modern mode.

## Important APIs/data structures
- `TARGET_HPUX_11_11` and `TARGET_HPUX_11_31`.
- Overridden `STARTFILE_SPEC` selecting `unix95`, `unix98`, or default `unix2003` support objects based on `-munix=*`, in addition to the standard profiled/non-profiled crt0 logic.

## Control flow
Like the other minor HP-UX overlays, this only participates in GCC spec expansion during link command construction.

## Dependencies
- Builds on `pa-hpux11.h`.
- Assumes HP-UX 11.31 runtime object names and the availability of `unix2003%O%s`.

## Integration points
- Final version-specific layer in the HP-UX PA header family included in this work item.
- Encodes the expected OS standards default without changing the underlying compiler backend hooks.

## Risks
- Wrong default standards object would create user-visible ABI/header mismatches relative to HP-UX 11.31 expectations.

## Test/build signals
- Tests should inspect startup-object selection for explicit `-munix=95`, `-munix=98`, `-munix=93`, and default operation on HP-UX 11.31.
