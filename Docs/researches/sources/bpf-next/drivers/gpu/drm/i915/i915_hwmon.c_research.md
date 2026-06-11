# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_hwmon.c

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_hwmon.c`
Purpose: implements i915 `hwmon` exposure for dGPU telemetry and controls, including temperature, voltage, power limits, energy counters, current limit, and fan RPM via sysfs/hwmon callbacks. Key symbols: `struct i915_hwmon`, `struct hwm_drvdata`, `hwm_*_read/write/is_visible()`, `i915_hwmon_register()/unregister()`, and reset helpers `i915_hwmon_power_max_disable()/restore()`. Dependencies/integration: heavily uses `intel_uncore` MMIO/PCODE access plus runtime PM; binds one device-wide hwmon node and optional per-GT energy nodes. Risks/study notes: overflow handling for `energy_status_*` is explicit and lock-protected; PL1 writes coordinate with GuC reset via waitqueue; visibility is platform/register driven, so register validity and DG1/DG2 gating are central to understanding behavior.
