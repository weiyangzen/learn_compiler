# Research: sources/gcc/libatomic/config/powerpc/host-config.h

## Purpose
Sets PowerPC memory-order policy for libatomic, enabling relaxed and acquire-release fast paths while explicitly upgrading seq_cst operations to use full fences because glibc mutexes rely only on `lwsync`.

## Important APIs/Data Structures
- `WANT_SPECIALCASE_RELAXED` and `WANT_SPECIALCASE_ACQREL` request optimized generic paths.
- `pre_seq_barrier` and `post_seq_barrier` inject a seq_cst thread fence only when `model == __ATOMIC_SEQ_CST`.
- `pre_post_seq_barrier` marks the hooks as available.

## Control Flow
The runtime control flow is the single seq_cst check inside the inline barrier helpers. Everything else is compile-time policy layered before the next `host-config.h`.

## Dependencies
- GCC `__atomic_thread_fence`.
- Generic libatomic sources that look for the special-case macros and barrier hooks.

## Integration Points
Fallback code in generic atomics uses these helpers to compensate for the fact that acquire-release primitives on PowerPC are not strong enough for seq_cst. The header therefore works in tandem with both lock-free generic builtins and lock/protection-based slow paths.

## Risks
The file encodes a subtle memory-model distinction between `lwsync` and `hwsync`; if future target-specific code assumes acquire-release is already seq_cst-strength, ordering bugs can slip in. Since the implementation is purely inline policy, missing integration in generic call sites would not be obvious from this header alone.

## Test/Build Signals
PowerPC builds should emit dedicated relaxed and acq_rel branches in generic atomics. Seq_cst litmus tests are the key runtime signal because they validate the explicit full-fence upgrade this header exists to provide.
