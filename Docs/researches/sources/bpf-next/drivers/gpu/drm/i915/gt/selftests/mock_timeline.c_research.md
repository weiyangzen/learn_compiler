# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftests/mock_timeline.c

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftests/mock_timeline.c`
- Purpose/integration: Minimal selftest initializer/finalizer for `struct intel_timeline`, avoiding full GT setup.
- Key symbols/deps/risks: `mock_timeline_init()` seeds mutexes, active-fence state, request lists, and syncmap with `gt = NULL`; `mock_timeline_fini()` only frees the syncmap. Safe for unit-style tests, but intentionally incomplete for production use because it does not wire a real GT or lifecycle beyond basic container state.
