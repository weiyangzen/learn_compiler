# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/mock_uncore.h

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/mock_uncore.h`
Header exposing `mock_uncore_init()`. Integration role is straightforward fixture setup for mock i915 devices. Study note: no teardown API is needed because the backing implementation only installs function pointers.
