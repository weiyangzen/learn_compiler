# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/mock_context.h

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/mock_context.h`
Purpose: header exposing mock/live/kernel context helpers for selftests.
Key symbols: declarations for `mock_init_contexts`, `mock_context`, `live_context`, `kernel_context`, and close helpers.
Dependencies/integration: included by multiple selftest sources to standardize context setup.
Risks/study notes: no logic; useful as the map of supported context-construction modes in this subset.
