# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_rc6.h

Source group: `group-001681-3cbfbf10d7e7`
Grouped report: `Docs/researches/groups/group-001681-3cbfbf10d7e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_rc6.h`
- Purpose: declaration header for RC6 selftests.
- Important symbols/configuration: exports `live_rc6_ctx_wa()` and `live_rc6_manual()`.
- Dependencies: none visible beyond consumers including the header.
- Integration role: supplies the small public interface for GT selftest registration elsewhere.
- Risks: none beyond interface drift.
- Study notes: pairs with `selftest_rc6.c`; no extra configuration lives here.
