# Research: sources/gcc/gcc/config/pa/pa-hpux1010.h

## Purpose
This header is a narrow HP-UX 10.10 specialization for PA-RISC. It mainly tags the target as HP-UX 10.10 and adjusts the startup object selection to include UNIX 95 support when appropriate.

## Important APIs/data structures
- `TARGET_HPUX_10_10` flag.
- Overridden `STARTFILE_SPEC` selecting profiling or normal `crt0` plus `unix95%O%s` unless `-munix=93` is requested.

## Control flow
The file only affects driver/spec expansion. During link command construction, GCC picks the correct crt object and conditionally adds the UNIX 95 support object.

## Dependencies
- Builds on top of `pa-hpux.h`.
- Depends on GCC spec-string evaluation and the existence of `unix95` support objects in the target runtime.

## Integration points
- Acts as a versioned overlay in the HP-UX PA header stack.
- Coordinates with the `flag_pa_unix` / `-munix=*` style configuration used in later HP-UX headers, though here the logic is purely spec-string based.

## Risks
- Incorrect startup-object selection would break runtime initialization or request the wrong HP-UX conformance layer.

## Test/build signals
- The main signal is a correct link line for HP-UX 10.10 with and without profiling and with different `-munix` variants.
