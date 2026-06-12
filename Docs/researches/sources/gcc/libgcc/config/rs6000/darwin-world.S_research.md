# Research: sources/gcc/libgcc/config/rs6000/darwin-world.S

## Purpose
Implements Darwin exception-handling `save_world` and restore routines that save floating-point state, GPRs, CR, and optionally Altivec state depending on runtime CPU capability.

## Important APIs/data structures
- Exports private `save_world`, `rest_world`, and `eh_rest_world_r10`.
- Uses the global `__cpu_has_altivec` through a non-lazy pointer.
- Saves `VRSAVE` alongside `v20`-`v31` when vector state is active.

## Control flow
- `save_world` saves LR, probes whether Altivec is available, saves FPRs/GPRs/CR, allocates the frame, and, if vectors exist, spills `v20`-`v31` plus `VRSAVE`.
- `rest_world` and `eh_rest_world_r10` recover the previous stack pointer, optionally restore EH data registers, test for Altivec again, restore vector state if present, then restore scalar state and branch back through CTR.
- The code must preserve CR scheduling assumptions for GCC3-era EH paths.

## Dependencies
- Darwin-only assembly; excluded on `__ppc64__`.
- Relies on `__cpu_has_altivec` supplied elsewhere by the system runtime.

## Integration points
- Core part of old Darwin PowerPC exception propagation where full machine-state save/restore cannot be decided purely at compile time.

## Risks
- Runtime feature probing and mixed save layouts make this code fragile.
- EH correctness depends on exact stack offsets for saved CR, GPRs, FPRs, vectors, and the optional stack adjust parameter.

## Test/build signals
- High-value tests throw exceptions through Altivec-using and non-Altivec code paths on 32-bit Darwin PowerPC.

