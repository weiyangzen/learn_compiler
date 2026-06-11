# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_random.c

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_random.c`
Purpose: small randomization utility layer used by many selftests.

Important symbols/configuration: `i915_prandom_u64_state()` composes two `u32` draws; `i915_prandom_shuffle()` is in-place Fisher-Yates using a 128-byte stack temp; `i915_random_order()` allocates and shuffles `[0..count)`; `igt_random_offset()` picks an aligned random range location with overflow/assert guards.

Dependencies/integration: uses kernel PRNG state, math helpers, and `range_overflows`; heavily reused by GTT, request, syncmap, and memory-region tests.

Risks: `i915_prandom_shuffle()` silently bails if element size exceeds 128 bytes; `igt_random_offset()` uses `BUG_ON`, so invalid caller ranges are fatal in test context.

Study notes: central for reproducing randomized failures when paired with `i915_selftest.random_seed`.
