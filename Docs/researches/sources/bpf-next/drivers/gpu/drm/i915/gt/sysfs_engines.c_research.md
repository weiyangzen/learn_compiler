# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/sysfs_engines.c

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/sysfs_engines.c`
- Purpose/integration: Builds `/sys/.../engine/<engine>/` nodes exposing engine identity, capabilities, and runtime scheduling/timeout tunables, plus a `.defaults` child with default values.
- Key symbols/deps/risks: Attribute handlers cover name/class/instance/MMIO/capabilities and writable knobs for busywait, timeslice, stop timeout, preempt timeout, and heartbeat; values are validated through `intel_clamp_*()` helpers and sometimes re-arm active timers. Integration is via `intel_engines_add_sysfs()`, and the main risks are partial-setup failure paths, sparse capability-name tables, and the unusual `goto`/`if (0)` error-label pattern that makes cleanup flow easy to misread.
