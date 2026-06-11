# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftests/mock_timeline.h

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftests/mock_timeline.h`
- Purpose/integration: Tiny public header exposing the mock timeline helpers to selftests.
- Key symbols/deps/risks: Forward-declares `struct intel_timeline` and exports `mock_timeline_init()` / `mock_timeline_fini()`. No policy here; it just marks the mock API boundary.
