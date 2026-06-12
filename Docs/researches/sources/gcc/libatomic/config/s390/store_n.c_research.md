# Research: sources/gcc/libatomic/config/s390/store_n.c

## Purpose
Provides the s390-specific 16-byte store override, using hardware atomics on aligned destinations and protected software assignment on misaligned ones.

## Important APIs/Data Structures
- `SIZE(libat_store)` is defined for `N == 16`.
- `__atomic_store_n` with `__builtin_assume_aligned` handles aligned stores.
- `pre_seq_barrier`, `protect_start`, `protect_end`, and `post_seq_barrier` guard the misaligned fallback.

## Control Flow
The function branches on `mptr` alignment. Aligned addresses use `__atomic_store_n(..., __ATOMIC_SEQ_CST)`. Misaligned addresses enter a protected region, assign `newval` to `*mptr`, release protection, and finish with a seq_cst post-barrier. Remaining widths come from the included generic `../../store_n.c`.

## Dependencies
- `libatomic_i.h`.
- s390 compiler support for 16-byte atomic stores.
- Host protection and barrier hooks.

## Integration Points
Together with the other s390 `*_n.c` overrides, this file ensures a consistent aligned-hardware versus misaligned-protected policy for 16-byte operations. It is a target-specific preemption of the generic store backend.

## Risks
Misaligned stores lose lock-free behavior and depend on the surrounding protection primitive. As with the load override, the aligned path is hardwired to seq_cst, which is safe but may be stronger than requested and therefore slower in some workloads.

## Test/Build Signals
Meaningful signals are aligned/misaligned 16-byte store tests, especially with concurrent loads and CAS operations, plus build confirmation that the compiler accepts 16-byte atomic store builtins for s390.
