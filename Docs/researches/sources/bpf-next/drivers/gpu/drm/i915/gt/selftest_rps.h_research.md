# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_rps.h

Source group: `group-001681-3cbfbf10d7e7`
Grouped report: `Docs/researches/groups/group-001681-3cbfbf10d7e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_rps.h`
- Purpose: declaration header for RPS selftests.
- Important symbols/configuration: exports the seven live RPS test entrypoints.
- Dependencies: none visible in the header itself.
- Integration role: centralizes the callable selftest surface for RPS-related registration elsewhere.
- Risks: interface-only.
- Study notes: mirrors the major functional categories in `selftest_rps.c`.
