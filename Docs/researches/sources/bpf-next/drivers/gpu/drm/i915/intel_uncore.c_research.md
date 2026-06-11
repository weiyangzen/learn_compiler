# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_uncore.c

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_uncore.c`
- Purpose: central MMIO/forcewake implementation for i915 uncore access, including register read/write dispatch, forcewake domain setup, MMIO debug, suspend/resume handling, and register polling helpers.
- Important symbols/config: `intel_uncore_forcewake_get/put*()`, `intel_uncore_init_mmio()`, `intel_uncore_fw_domains_init()`, huge forcewake/shadow tables, `__intel_wait_for_register*()`, user forcewake wrappers, and selftest includes under `CONFIG_DRM_I915_SELFTEST`.
- Dependencies/integration: tightly couples runtime PM (`assert_rpm_wakelock_held`), GT/platform macros, IOSF/PMIC bus notifier flow, tracepoints (`trace_i915_reg_rw`), forcewake domain timers, and platform-specific MMIO/register maps.
- Risks: this file encodes hardware-specific forcewake coverage tables; wrong ranges or shadow tables can cause dead MMIO, unnecessary wakes, or missed wakeups. Timer-based delayed release and `wake_count` accounting are concurrency-sensitive. Suspend/resume paths deliberately unregister PMIC notifier and reset forcewake state.
- Study notes: read/write dispatch is selected at init time through `uncore->funcs`; pre-gen6, gen6/gen7, fw-table, vGPU, and media-GT paths differ substantially. `find_fw_domain()` plus `is_shadowed()` are core to understanding automatic forcewake behavior.
