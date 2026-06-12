# Research: sources/gcc/libatomic/config/arm/host-config.h

## Purpose
Supplies ARM host ordering policy identical in spirit to the AArch64 variant: keep relaxed operations cheap while adding explicit seq_cst fences around fallback code that may otherwise only provide acquire-release semantics.

## Important APIs/Data Structures
- `WANT_SPECIALCASE_RELAXED` enables relaxed-operation specialization in generic atomics.
- `pre_seq_barrier` and `post_seq_barrier` conditionally emit a seq_cst thread fence.
- `pre_post_seq_barrier` advertises that both hooks are provided.

## Control Flow
The runtime logic is limited to the inline `model == __ATOMIC_SEQ_CST` guard. All other behavior is compile-time configuration layered before `#include_next <host-config.h>`.

## Dependencies
- GCC `__atomic_thread_fence`.
- The downstream `host-config.h` chain for protection primitives and other platform hooks.

## Integration Points
This header is consumed by generic ARM libatomic fallbacks and by Linux ARM code paths that may rely on kernel helpers or lock-based protection. It ensures seq_cst requests are upgraded even when the lower-level mechanism is weaker.

## Risks
Like the AArch64 variant, the policy depends on all slow-path implementations honoring these hook points. If some ARM path bypasses them, seq_cst correctness becomes architecture-dependent. The header also duplicates policy that exists in other architectures, so divergence between files is an audit risk.

## Test/Build Signals
Successful ARM builds should show the relaxed special-case enabled and seq_cst barriers available. Ordering-focused libatomic tests, especially on fallback paths rather than native `ldrex/strex` fast paths, are the most relevant runtime signal.
