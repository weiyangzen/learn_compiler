# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_rc6.c

Source group: `group-001681-3cbfbf10d7e7`
Grouped report: `Docs/researches/groups/group-001681-3cbfbf10d7e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_rc6.c`
- Purpose: tests manual RC6 entry/exit and a context-info workaround related to RC6 behavior.
- Important symbols/configuration: `rc6_residency()` aggregates RC6/RC6p/RC6pp residency. `live_rc6_manual()` disables RC6, measures residency/power in RC0, manually parks into RC6, re-measures residency/power, and restores normal state. `__live_rc6_ctx()` emits a register store of `GEN8_RC6_CTX_INFO`; `live_rc6_ctx_wa()` checks that reading it does not force engine resets.
- Dependencies: runtime PM, RPS actual-frequency reads, RC6 control helpers, RAPL power measurement (`librapl`), request/ring helpers, and engine reset counters.
- Integration role: validates both explicit RC6 control semantics and that a specific context-info register access is safe on Gen8+.
- Risks: power-based assertions depend on RAPL availability and noise; some platforms are explicitly skipped (VLV/CHV, pre-Gen8 for ctx WA). The manual test assumes residency and energy move enough over a 1s interval to distinguish RC0 from RC6.
- Study notes: `live_rc6_manual()` is effectively a power-management integration test, not just a register readback test.
