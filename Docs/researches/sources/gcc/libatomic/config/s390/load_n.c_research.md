# Research: sources/gcc/libatomic/config/s390/load_n.c

## Purpose
Provides the s390-specific 16-byte load override, preferring hardware atomic loads on aligned addresses and a protected software read on misaligned ones.

## Important APIs/Data Structures
- `SIZE(libat_load)` is specialized for `N == 16`.
- `__atomic_load_n` with `__builtin_assume_aligned` supplies the aligned path.
- `pre_seq_barrier`, `protect_start`, `protect_end`, and `post_seq_barrier` wrap the fallback path.

## Control Flow
If `mptr` is 16-byte aligned, the function returns `__atomic_load_n(..., __ATOMIC_SEQ_CST)`. Otherwise it enters the generic protected fallback shape: seq_cst pre-barrier, protected raw load of `*mptr`, protection release, seq_cst post-barrier, return loaded value. The file then includes `../../load_n.c` for other widths.

## Dependencies
- `libatomic_i.h`.
- s390 compiler builtin support for 16-byte atomic load.
- Active host-config hooks for protected fallbacks.

## Integration Points
This file aligns with the s390 exchange/store/CAS overrides so all 16-byte operations use the same alignment gate. It prevents the generic `load_n.c` from trying to decide independently for this target/width combination.

## Risks
The aligned path is seq_cst even if the caller asked for weaker ordering, which may be conservative but avoids mixed semantics across implementations. Misaligned loads are no longer read-only in the lock-free sense; they rely on external protection and can incur heavier synchronization than callers may expect.

## Test/Build Signals
Tests should cover aligned and misaligned 16-byte loads and verify interaction with concurrent 16-byte stores/CAS on the same object. Build success also implicitly checks that the compiler exposes 16-byte atomic load support on s390.
