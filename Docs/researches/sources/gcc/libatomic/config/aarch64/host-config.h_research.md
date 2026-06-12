# Research: sources/gcc/libatomic/config/aarch64/host-config.h

## Purpose
Defines AArch64 host-side memory-order policy for libatomic by enabling relaxed fast paths while restoring explicit seq_cst fences around operations whose lower-level primitives are only acquire-release strength.

## Important APIs/Data Structures
- `WANT_SPECIALCASE_RELAXED` tells generic atomics code to generate a dedicated relaxed path.
- `pre_seq_barrier(int model)` emits `__atomic_thread_fence(__ATOMIC_SEQ_CST)` only for seq_cst requests.
- `post_seq_barrier(int model)` mirrors the pre-barrier and is advertised via `pre_post_seq_barrier`.
- `#include_next <host-config.h>` delegates the remaining host configuration chain to the next layer.

## Control Flow
At compile time the header injects inline helpers before the generic host configuration is included. At runtime the only branching is the `model == __ATOMIC_SEQ_CST` check inside `pre_seq_barrier`; non-seq_cst operations skip the extra fence, while seq_cst operations pay a full fence both before and after when generic code calls the pair.

## Dependencies
- GCC atomic builtin `__atomic_thread_fence`.
- The next `host-config.h` in the include search path for remaining protection and lock configuration.

## Integration Points
Generic implementations such as `cas_n.c` and other width-generic atomics call `pre_seq_barrier` and `post_seq_barrier` when they fall back to protected critical sections. This header makes those generic paths safe on AArch64 even when underlying library or OS primitives only provide acquire-release ordering.

## Risks
The policy assumes that adding fences only around seq_cst operations is enough and that relaxed operations should avoid DMB overhead entirely. If some target-specific fast path already provides seq_cst ordering internally, these extra fences may be redundant. If callers forget to route fallback paths through the provided barrier hooks, the documented seq_cst fixup is bypassed.

## Test/Build Signals
The main build signal is successful inlining through repeated inclusion of generic atomics sources with `WANT_SPECIALCASE_RELAXED` active. Runtime validation should focus on seq_cst litmus tests and on ensuring relaxed AArch64 atomics do not regress performance by unnecessarily taking fences.
