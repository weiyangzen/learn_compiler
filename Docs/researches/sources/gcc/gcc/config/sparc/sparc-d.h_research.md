# Research: sources/gcc/gcc/config/sparc/sparc-d.h

## Purpose
This header declares and binds the SPARC-specific D front-end hooks.

## Important APIs/Data Structures
- Function declarations `sparc_d_target_versions` and `sparc_d_register_target_info`.
- Hook macros `TARGET_D_CPU_VERSIONS` and `TARGET_D_REGISTER_CPU_TARGET_INFO`.

## Control Flow
The file itself contains no executable control flow. It lets the D target hook table resolve SPARC-specific callbacks implemented in `sparc-d.cc`.

## Dependencies
It depends on the D front-end target hook contract and on the matching implementation file.

## Integration Points
Included by SPARC D-target configuration so the GCC D front end uses SPARC-specific builtin version and target-info providers.

## Risks
The main risk is declaration drift or accidental omission, which would disconnect the D front end from SPARC-specific metadata.

## Test/Build Signals
Compilation and linkage of the D front end against SPARC targets is the direct build signal; runtime signals come from the behavior tested through `sparc-d.cc`.
