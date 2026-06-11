# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_opregion.h

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_opregion.h`
- Purpose: public OpRegion API with `CONFIG_ACPI` gating.
- Important symbols: setup/cleanup/register/unregister, suspend/resume, ASLE presence/interrupt, encoder/adapter notification, panel type/EDID/VBT accessors, headless SKU query, debugfs registration.
- Dependencies: `pci_power_t`, forward declarations for display/connector/encoder.
- Integration role: hides ACPI-conditional implementation behind inline stubs when ACPI is disabled.
- Risks/study notes: callers can use the API unconditionally; non-ACPI builds silently degrade to no-op or “not present.”
