# Research: sources/gcc/libatomic/host-config.h
## Purpose
- Supplies the common host-side policy layer that translates configure results into barrier helpers and optional compare-exchange aliases used by the rest of libatomic.

## Important APIs/Data Structures
- Defines `atomic_compare_exchange_n` and `atomic_compare_exchange_w` aliases when exact-size or word-size CAS is available.
- Defines `maybe_specialcase_relaxed`, `maybe_specialcase_acqrel`, `pre_barrier`, `post_barrier`, `pre_seq_barrier`, and `post_seq_barrier`.

## Control Flow
- All behavior is compile-time selected through macros based on target preferences such as `WANT_SPECIALCASE_RELAXED`, `WANT_SPECIALCASE_ACQREL`, and `__OPTIMIZE_SIZE__`.
- The default barriers emit `__atomic_thread_fence` for non-relaxed and optionally seq-cst cases; sequence barriers default to no-ops because some locking schemes already provide ordering.

## Dependencies
- Included from `libatomic_i.h` after target-specific host configuration has had a chance to override pieces.
- Depends on configure-provided `HAVE_ATOMIC_CAS`/`WSIZE(HAVE_ATOMIC_CAS)` and on compiler fence builtins.

## Integration Points
- Every sized and generic runtime operation uses these helpers to decide whether to surround CAS or lock fallbacks with fences.
- This file is the hinge between target-specific overrides and the generic implementation code.

## Risks
- Any barrier mismatch here affects the memory-model correctness of many runtime entry points at once.
- The relaxed and acq_rel special-case macros trade code size for faster paths; the wrong choice can either bloat code or over-fence operations.
- The no-op default `pre_seq_barrier`/`post_seq_barrier` assumes the lock path already provides enough ordering.

## Test/Build Signals
- No direct tests exist for this header, but its macros shape virtually all compiled implementations and therefore influence most listed libatomic tests.
- Build differences appear when optimization-for-size or special-case target macros are toggled.
