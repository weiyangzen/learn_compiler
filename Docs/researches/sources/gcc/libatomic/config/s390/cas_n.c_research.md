# Research: sources/gcc/libatomic/config/s390/cas_n.c

## Purpose
Overrides 16-byte compare-exchange on s390 so the library uses the hardware path whenever the target address is 16-byte aligned, matching compiler builtin behavior and avoiding mixed hardware/software access patterns on the same object.

## Important APIs/Data Structures
- `SIZE(libat_compare_exchange)` is specialized for `N == 16`.
- `__builtin_assume_aligned(mptr, 16)` and `__atomic_compare_exchange_n` feed the aligned hardware path.
- `pre_seq_barrier`, `protect_start`, `protect_end`, and `post_seq_barrier` implement the misaligned software fallback.
- The file ends by including `../../cas_n.c` for other sizes.

## Control Flow
The function first checks whether `mptr` is 16-byte aligned. If so, it forwards directly to `__atomic_compare_exchange_n` with seq_cst success ordering and relaxed failure ordering, letting the compiler emit the `cdsg`-backed hardware sequence. If the address is misaligned, it enters a protected critical section, compares the 16-byte value against `*eptr`, writes either `newval` or the observed old value, and returns the success flag.

## Dependencies
- `libatomic_i.h`.
- s390 hardware support exposed through the compiler’s 16-byte compare-exchange builtin.
- Host-config protection and barrier hooks for the misaligned fallback.

## Integration Points
This file plugs into the generic compare-exchange family by defining the 16-byte case and then including the generic backend for everything else. It intentionally mirrors the exchange/load/store s390 overrides so all wide operations make the same aligned-versus-protected decision.

## Risks
The aligned path hardcodes seq_cst ordering, so it may be stronger than some callers requested, but that is consistent with the intent to avoid mixing mechanisms. The larger risk is the misaligned case: it is not lock-free and depends entirely on the host protection primitive for atomicity.

## Test/Build Signals
Relevant coverage includes 16-byte CAS tests on aligned and intentionally misaligned addresses, verifying that both paths work and that mixed compiler/library accesses remain coherent. Build success also depends on the compiler supporting 16-byte `__atomic_compare_exchange_n` for s390.
