# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_atomic.h

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_atomic.h`
Purpose: interface for atomic-phase helpers.

Important symbols/configuration: `struct igt_atomic_section` names a phase plus begin/end hooks; exports `igt_atomic_phases`.

Dependencies/integration: consumed by tests that iterate across atomicity levels.

Risks: none beyond callers respecting begin/end pairing.

Study notes: simple descriptor header.
