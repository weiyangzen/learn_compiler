# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_reset.c

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_reset.c`
- Purpose: full GPU/engine reset and wedging framework, including guilty-context accounting, hardware reset backends, GuC/display coordination, SFC lock workarounds, global wedge/unwedge, and reset synchronization.
- Important symbols/configuration: `mark_guilty()/mark_innocent()`, reset backends (`i915_do_reset`, `gen6_reset_engines`, `gen8_reset_engines`, `__gen11_reset_engines`, etc.), `intel_gt_reset()`, `intel_gt_handle_error()`, `intel_gt_set_wedged()/unset_wedged()`, `intel_gt_reset_trylock()`, `intel_engine_reset()`, wedge timeout helpers, and WA helpers like `wa_14015076503_*`.
- Dependencies/integration: spans PCI config-space resets, uncore register resets, engine callbacks (`prepare/finish/cancel`), runtime PM, GuC/uc reset flows, display reset, request/timeline cleanup, SRCU/waitqueue serialization, and user-visible uevents.
- Risks/study notes: this is concurrency-heavy and failure-sensitive code. There are multiple fallback layers (engine reset, global reset, wedge), generation-specific hardware handshakes, and explicit serialization against memory shrinking and active request submission.
