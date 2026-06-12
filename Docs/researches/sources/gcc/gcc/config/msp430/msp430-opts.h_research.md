# Research: sources/gcc/gcc/config/msp430/msp430-opts.h

## Purpose
Declares MSP430 target option enumerations that encode hardware multiplier selection, CPU/ISA family selection, and large-memory region policies.

## Important APIs/data structures
- `enum msp430_hwmult_types`: `NONE`, `AUTO`, `SMALL`, `LARGE`, `F5SERIES`.
- `enum msp430_cpu_types`: classic MSP430, MSP430X default/explicit variants, and MSP430Xv2 variants.
- `enum msp430_regions`: `ANY`, `EITHER`, `LOWER`, `UPPER`.

## Control flow
- No runtime logic here. The enums define option values that drive switches and comparisons in backend and driver code.

## Dependencies
- Used by generated option code from `msp430.opt` and by handwritten logic in `msp430.cc` and `driver-msp430.cc`.
- Comments show one nontrivial semantic: `MSP430_CPU_MSP430X_DEFAULT` is a placeholder meant to be overridden by explicit `-mcpu=`.

## Integration points
- Feeds `target_cpu`, `msp430_hwmult_type`, and region-setting variables used in target hooks, library selection, and diagnostics.

## Risks
- These enums are part of an implicit contract with generated option parsers; reordering values could silently break existing logic.
- The distinction between default and explicit CPU choices is central to warning behavior and auto-detection from `-mmcu`.

## Test/build signals
- Option-processing tests should verify the enumerators map to the intended command-line flags.
- Warning and auto-detection tests should specifically cover the `MSP430_CPU_MSP430X_DEFAULT` sentinel behavior.
