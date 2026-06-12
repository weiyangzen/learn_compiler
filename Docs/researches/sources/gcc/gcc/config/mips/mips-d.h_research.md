# Research: sources/gcc/gcc/config/mips/mips-d.h

## Purpose
This header wires the MIPS D frontend hook implementations into the target hook macro interface.

## Important APIs/Data Structures
- Declares `mips_d_target_versions()` and `mips_d_register_target_info()`.
- Defines `TARGET_D_CPU_VERSIONS` and `TARGET_D_REGISTER_CPU_TARGET_INFO` to those functions.

## Control Flow
The header is declarative. The D frontend target hook framework expands the macros to call the implementations from `mips-d.cc`.

## Dependencies
- Depends on `mips-d.cc` providing the declared functions.

## Integration Points
- Forms the binding layer between the D frontend and the MIPS target-specific D hook implementation.

## Risks
- Small interface surface, but stale declarations or missing macro hookups would disable MIPS-specific D target behavior.

## Test/Build Signals
The main signal is successful D target-hook compilation and execution on MIPS targets.
