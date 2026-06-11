# Research: sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_wm.h

Source group: `group-001646-258903585231`
Grouped report: `Docs/researches/groups/group-001646-258903585231_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_wm.h`
- Purpose: public interface for the legacy watermark module.
- Important symbols: `ilk_disable_cxsr()`, `ilk_wm_sanitize()`, `intel_set_memory_cxsr()`, `i9xx_wm_init()`.
- Dependencies/config: uses `#ifdef I915` to provide real prototypes only when built inside the driver; otherwise exports no-op inline stubs.
- Integration role: lets the rest of display code invoke watermark init/sanitize/CxSR control without depending on implementation details.
- Risks: the stubbed-out non-`I915` path can hide accidental linkage/config mistakes if callers assume behavior exists.
- Study notes: this header is intentionally thin; behavior lives entirely in `i9xx_wm.c`.
