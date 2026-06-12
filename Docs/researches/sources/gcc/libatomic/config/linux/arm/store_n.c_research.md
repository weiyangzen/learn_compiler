# Research: sources/gcc/libatomic/config/linux/arm/store_n.c

## Purpose
Supplies the Linux ARM store counterpart to `load_n.c`, routing ordered stores through the kernel DMB helper on systems without architectural barrier instructions.

## Important APIs/Data Structures
- `SIZE(libat_store)` is defined under the same `N <= WORDSIZE` and no-DMB conditions as the load override.
- `maybe_specialcase_relaxed(smodel)` gates the barrier-free fast path.
- `__kernel_dmb()` provides the Linux-specific barrier primitive.

## Control Flow
Relaxed stores write directly to `*mptr`. Stronger memory orders execute `__kernel_dmb()`, perform the store, and execute `__kernel_dmb()` again. The file then includes the generic `../../../store_n.c` so unsupported widths or configurations still receive a definition.

## Dependencies
- `libatomic_i.h` for generic macros and memory-order helpers.
- `config/linux/arm/host-config.h` for `__kernel_dmb`.

## Integration Points
This override works with the Linux ARM host configuration and the generic store backend. It ensures old ARM Linux targets use the kernel’s barrier facility instead of emitting a generic compiler fence sequence that the file comment considers undesirable.

## Risks
As with the load override, correctness assumes the helper barrier exists and matches the memory model expected by libatomic. The function ignores distinctions among non-relaxed models and treats them all as a double-barrier store, which is safe but potentially more expensive than necessary.

## Test/Build Signals
The clearest build signal is that this file only compiles into no-DMB Linux ARM configurations. Runtime validation should use release/seq_cst store ordering tests and verify that relaxed stores avoid helper calls.
