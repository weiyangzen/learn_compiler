# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_crt.c

Source group: `group-001649-54928522edd0`
Grouped report: `Docs/researches/groups/group-001649-54928522edd0_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_crt.c`
- Purpose: full analog CRT connector/encoder implementation, including probing, EDID retrieval, hotplug/load-detect, mode validation, DPMS, and platform-specific enable/disable sequences.
- Important symbols/configuration: `struct intel_crt` adds `force_hotplug_required` and `adpa_reg`; detection flows through `intel_crt_detect_hotplug()`, `intel_crt_detect_ddc()`, and `intel_crt_load_detect()`. Config/enable paths split across legacy, PCH-split, and HSW/DDI variants.
- Dependencies/integration: uses generic connector helpers, GMBUS/DDC, hotplug IRQ helpers, load-detect pipe acquisition, PCH/DDI/FDI sequencing, and CRT register definitions.
- Risks/study notes: analog detection is fragile by design, so the code contains DMI blacklists, GPIO bit-bang EDID fallback, forced hotplug triggers, and explicit refusal to run load-detect on HPD-capable systems. `intel_crt_init()` also probes whether DAC enable “sticks” to infer fuse-off status, a notable hardware quirk.
