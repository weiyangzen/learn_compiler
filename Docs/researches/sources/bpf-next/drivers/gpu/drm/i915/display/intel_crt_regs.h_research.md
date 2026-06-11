# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_crt_regs.h

Source group: `group-001649-54928522edd0`
Grouped report: `Docs/researches/groups/group-001649-54928522edd0_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_crt_regs.h`
- Purpose: ADPA register and bit definitions for analog CRT output control and hotplug detection.
- Important symbols/configuration: `ADPA`, `PCH_ADPA`, `VLV_ADPA`, plus DAC enable, pipe select, hotplug timing/voltage fields, and sync polarity bits.
- Dependencies/integration: used directly by `intel_crt.c` for detection, mode flags, and DPMS programming.
- Risks/study notes: these fields are old but still central to analog support; the hotplug macros explain why the CRT driver assembles fairly dense bit patterns during reset and detect cycles.
