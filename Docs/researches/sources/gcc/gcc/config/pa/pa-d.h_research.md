# Research: sources/gcc/gcc/config/pa/pa-d.h

## Purpose
This header exposes the HPPA D front-end hook implementations and binds the D target-hook macros to the local PA-specific functions in `pa-d.cc`.

## Important APIs/data structures
- Function declarations: `pa_d_target_versions`, `pa_d_register_target_info`.
- Hook mappings: `TARGET_D_CPU_VERSIONS` and `TARGET_D_REGISTER_CPU_TARGET_INFO`.

## Control flow
There is no executable logic in the header. Its control-flow role is indirection: when the D front end invokes the target hook macros, GCC resolves them to the HPPA-specific implementations declared here.

## Dependencies
- Depends on `pa-d.cc` to provide the declared functions.
- Depends on GCC D front-end infrastructure recognizing the `TARGET_D_*` hook macros.

## Integration points
- Connects HPPA backend state to the D front end.
- Is the minimal declaration layer needed so the PA configuration can advertise D-specific target behavior without polluting the generic PA headers.

## Risks
- Prototype or hook-name drift would break D target integration at compile time.
- Because it is small and hook-oriented, any extension to D target info requires synchronized edits here and in `pa-d.cc`.

## Test/build signals
- Successful D target glue compilation is the main signal.
- Functional validation comes indirectly from D version and target-info queries reaching the expected HPPA handlers.
