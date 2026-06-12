# Research: sources/gcc/libatomic/config/linux/arm/load_n.c

## Purpose
Overrides the generic ARM load implementation for Linux systems that lack architectural DMB support, using the kernel helper barrier instead of the compiler’s heavier synchronization sequence.

## Important APIs/Data Structures
- `SIZE(libat_load)` is defined when `N <= WORDSIZE` and neither `HAVE_DMB` nor `HAVE_DMB_MCR` is present.
- `maybe_specialcase_relaxed(smodel)` decides whether the load can skip barriers entirely.
- `__kernel_dmb()` is the Linux helper barrier supplied by `config/linux/arm/host-config.h`.

## Control Flow
The function takes a direct load for relaxed requests. For stronger memory orders, it issues `__kernel_dmb()`, performs the load, then issues `__kernel_dmb()` again to approximate the required ordering. After defining this override, the file includes the generic `../../../load_n.c` for all other cases or widths.

## Dependencies
- `libatomic_i.h` for `SIZE`, `UTYPE`, and `maybe_specialcase_relaxed`.
- Linux ARM host configuration for the `__kernel_dmb` helper and DMB capability macros.

## Integration Points
This file is part of the layered ARM/Linux override path. It replaces the generic builtin-based load only in the corner where the target lacks hardware DMB and the library prefers the kernel helper page for barriers.

## Risks
The override handles only `N <= WORDSIZE`, so larger loads still depend on generic or target-specific fallbacks elsewhere. The barrier strategy is conservative and may be slower than needed, but the larger correctness risk is assuming the kernel helper is always present and matches the required ordering semantics on every supported Linux ARM environment.

## Test/Build Signals
Compilation for Linux ARM without `HAVE_DMB` or `HAVE_DMB_MCR` should select this definition and mark `DONE`. Relevant runtime signals are ordering litmus tests around non-relaxed loads on old ARM kernels, ensuring the helper barrier path behaves differently from the compiler’s default synchronization sequence.
