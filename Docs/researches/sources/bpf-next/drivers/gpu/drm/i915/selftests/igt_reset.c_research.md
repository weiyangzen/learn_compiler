# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_reset.c

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_reset.c`
Purpose: small reset-control helpers for selftests.

Important symbols/configuration: `igt_global_reset_lock/unlock()` acquire global and per-engine reset backoff bits manually; `igt_force_reset()` wedges then triggers `intel_gt_reset()` and reports whether GT recovered.

Dependencies/integration: manipulates `gt->reset.flags/queue` directly and depends on engine enumeration.

Risks: highly intrusive; misuse can deadlock/reset-interfere with concurrent paths. Intended for controlled selftest use only.

Study notes: exposes the lowest-level reset gating visible in this subset.
