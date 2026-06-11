# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/mock_gtt.h

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/mock_gtt.h`
Header for mock GTT setup. It exposes GGTT init/fini and mock PPGTT creation. Integration role is test fixture wiring for code that expects VM objects. Study note: no ownership comments here, so call sites must know whether returned PPGTT is separately freed elsewhere.
