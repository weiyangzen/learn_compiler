# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/mock_context.c

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/mock_context.c`
Purpose: constructors/helpers for mock, live, and kernel GEM contexts used throughout selftests.
Key symbols: `mock_context()` manually allocates a context and optionally a mock PPGTT; `live_context()` creates a real file-backed context and registers it in `context_xa`; `kernel_context()` creates an unbannable persistent context optionally sharing a supplied VM.
Dependencies/integration: depends on `proto_context_create`, `i915_gem_create_context`, default engine population, mock PPGTT creation, and file-private context registration.
Risks/study notes: `live_context()` differs from `kernel_context()` in file registration and lifetime semantics; many tests assume these helpers set `no_error_capture` and persistence to minimize unrelated teardown or capture behavior.
