# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_gmbus.h

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_gmbus.h`
Public GMBUS API and pin-number constants across platform families. Important symbols: `GMBUS_PIN_*`, setup/teardown/get-adapter, force-bit controls, reset, IRQ handler, and AKSV output helper. Study note: pin numbering is architecture-specific, so callers should validate via `intel_gmbus_is_valid_pin()`.
