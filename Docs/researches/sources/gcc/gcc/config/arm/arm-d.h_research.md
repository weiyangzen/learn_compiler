# Research: sources/gcc/gcc/config/arm/arm-d.h

## Purpose
This header wires ARM-specific D frontend helpers into GCC's D target hook system. It is purely declarative and exists so the ARM backend can advertise the two hook implementations defined in `arm-d.cc`.

## Important APIs/data structures
- Declares `arm_d_target_versions()` and `arm_d_register_target_info()`.
- Defines `TARGET_D_CPU_VERSIONS` and `TARGET_D_REGISTER_CPU_TARGET_INFO` as the ARM hook implementations.

## Control flow
There is no runtime control flow in the header itself. Its effect is preprocessor-driven: when included in the ARM D target configuration, GCC's generic D hook machinery resolves the target hook macros to the ARM functions.

## Dependencies
- Depends on `arm-d.cc` for the concrete implementations.
- Depends on the D frontend's expectation that these target hook macros exist and have compatible signatures.

## Integration points
- Included by ARM D target configuration code to bind D frontend hooks.
- Couples the generic D hook layer to ARM-specific behavior without adding extra wrapper code.

## Risks
- If the signatures in `arm-d.cc` change and this header is not updated, the failure will be compile-time.
- The file is small, but hook macro names are backend/frontend contract points, so accidental renaming would disconnect the ARM D integration.

## Test/build signals
- Successful GCC D frontend builds for ARM are the main signal.
- Any D target hook regression would typically show up as unresolved symbols or missing ARM-specific target behavior rather than subtle runtime bugs.
