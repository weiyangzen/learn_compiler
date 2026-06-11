# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/librapl.h

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/librapl.h`
Minimal declaration header for the RAPL selftest helper. It forward-declares `drm_i915_private` and exports support probing plus energy read APIs. Integration role is narrow: allow tests to compile against optional energy accounting without pulling in large implementation details. Study note: return type `u64` implies raw cumulative counter usage, not rate computation.
