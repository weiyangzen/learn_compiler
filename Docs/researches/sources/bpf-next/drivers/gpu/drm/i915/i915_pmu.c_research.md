# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_pmu.c

Source group: `group-001691-8902e8071aac`
Grouped report: `Docs/researches/groups/group-001691-8902e8071aac_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_pmu.c`
- Purpose: Linux perf PMU integration for i915 engine/frequency/RC6/interrupt metrics, separate from the OA stream interface.
- Important symbols/configuration: internal sampling timer runs at `FREQUENCY` 200 Hz; config decoding helpers split perf `attr.config` into GT, engine class/instance, and sample kind; `pmu_needs_timer()` decides whether the hrtimer must run; `i915_query_funcs` is unrelated here.
- Data collection path: engine events use direct MMIO sampling (`gen2_engine_sample`, `gen3_engine_sample`) unless busy stats exist; frequency events sample RPS state; RC6 uses residency counters when awake and a time-based approximation when runtime-suspended (`get_rc6()` with `sleep_last`); `i915_sample()` advances all enabled timer-based counters.
- Perf-core integration: `i915_pmu_event_init/add/start/stop/read/del` implement `struct pmu` callbacks; `create_event_attributes()` publishes perf sysfs event names like `actual-frequency`, `rc6-residency`, and per-engine `rcs0-busy`-style counters.
- Dependencies/integration: uses runtime PM, GT/engine PM helpers, RPS, RC6, engine stats, perf core registration, sysfs attribute helpers, and UAPI PMU config encodings from `i915_drm.h`.
- Risks: accuracy depends on periodic sampling for several counters; parked-GT RC6 reporting is approximate; exclusive MMIO access on Gen7 avoids cache-line hazards, so changing that logic is risky; enable-mask/reference-count bookkeeping must stay consistent across multiple perf listeners.
- Study notes: distinguish this subsystem from `i915_perf.c`: PMU is perf-core-facing and counter-oriented, OA is DRM FD stream-oriented and report-buffer-oriented. Follow `i915_pmu_register()` for discovery surface, then `i915_pmu_event_read()` for read semantics.
