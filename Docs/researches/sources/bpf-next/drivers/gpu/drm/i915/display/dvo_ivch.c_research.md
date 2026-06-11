# Research: sources/bpf-next/drivers/gpu/drm/i915/display/dvo_ivch.c

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/dvo_ivch.c`
- Purpose: i915 DVO driver for the Intel 82807AA IVCH LVDS bridge/panel fitter.
- Important symbols/config: 16-bit register access over a special I2C transaction pattern; backup register list is saved at probe for resume-time restoration; `mode_set()` enables panel fitting and computes scaling ratios when requested mode differs from adjusted panel mode.
- Dependencies: DVO framework, I2C messaging, DRM debug logging.
- Integration role: legacy LVDS bridge support with its own DPMS/reset sequencing.
- Risks/study notes: detection relies on the device responding at an address matching `VR00_BASE_ADDRESS_MASK`; `detect()` always returns connected after init; resume robustness depends on the backup list being complete.
