# Research: sources/gcc/gcc/config/pa/pa-hpux1111.h

## Purpose
This header is a focused HP-UX 11i/11.11 overlay. It flags the target as HP-UX 11.11 and changes startup object selection so UNIX 95 and UNIX 98 support objects are chosen according to `-munix=*`.

## Important APIs/data structures
- `TARGET_HPUX_11_11`.
- Overridden `STARTFILE_SPEC` that selects `unix95%O%s` for `-munix=95`, defaults to `unix98%O%s` unless `-munix=93`, and still selects the usual profiled/non-profiled crt0 object.

## Control flow
The file only affects link-driver spec expansion. GCC chooses the crt object and then conditionally appends the UNIX 95 or UNIX 98 support object.

## Dependencies
- Extends `pa-hpux11.h`.
- Depends on the same HP-UX runtime object naming conventions used by earlier HP-UX PA subtargets.

## Integration points
- Sits between the generic HP-UX 11 definition and later HP-UX 11.31 specialization.
- Influences runtime ABI flavor selection without changing the core PA code generator.

## Risks
- Incorrect default UNIX mode would alter header/runtime expectations for generated binaries.

## Test/build signals
- Verification is mainly link-line inspection across `-munix=93`, `-munix=95`, and default invocations on HP-UX 11.11.
