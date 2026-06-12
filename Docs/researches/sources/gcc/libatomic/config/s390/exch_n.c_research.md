# Research: sources/gcc/libatomic/config/s390/exch_n.c

## Purpose
Implements the s390-specific 16-byte exchange override so libatomic uses the hardware `cdsg`-backed builtin on aligned addresses and a protected software fallback only on misaligned ones.

## Important APIs/Data Structures
- `SIZE(libat_exchange)` is defined for `N == 16`.
- `__atomic_exchange_n` with `__builtin_assume_aligned(..., 16)` provides the aligned fast path.
- `pre_seq_barrier`, `protect_start`, `protect_end`, and `post_seq_barrier` support the fallback path.
- `../../exch_n.c` is included afterward to cover all other widths.

## Control Flow
The function branches on 16-byte alignment of `mptr`. Aligned addresses go directly through the builtin exchange with seq_cst ordering. Misaligned addresses enter a protected region, read the old 16-byte value, store the new one, exit protection, and return the old value.

## Dependencies
- `libatomic_i.h`.
- s390 compiler builtins for 16-byte exchange.
- Host protection/barrier hooks from the active host-config chain.

## Integration Points
This file is part of a coordinated s390 set with `cas_n.c`, `load_n.c`, and `store_n.c`, all ensuring that aligned 16-byte accesses consistently use hardware atomics when possible. It then falls back to the generic exchange backend for non-16-byte cases.

## Risks
The main correctness concern is ensuring aligned and misaligned accesses to the same logical object are not mixed unpredictably, which is why the file explicitly mirrors compiler behavior. The protected misaligned path is serialized rather than lock-free and may behave very differently under contention.

## Test/Build Signals
Aligned versus misaligned 16-byte exchange tests are the most direct signal. A useful integration test is mixing compiler-generated atomics and libatomic calls on aligned storage to confirm both use compatible hardware semantics.
