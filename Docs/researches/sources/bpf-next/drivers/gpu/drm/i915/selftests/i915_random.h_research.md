# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_random.h

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_random.h`
Purpose: public interface and seed macros for selftest random utilities.

Important symbols/configuration: `I915_RND_STATE` seeds from global `i915_selftest.random_seed`; `I915_RND_SUBSTATE` derives nested deterministic states; inline `i915_prandom_u32_max_state()` provides bias-free bounded `u32`.

Dependencies/integration: includes `../i915_selftest.h`, so global selftest config drives all randomized suites.

Risks: shared global seed means accidental reseeding would hurt reproducibility.

Study notes: this header explains why selftest failures can usually be replayed with `st_random_seed=`.
