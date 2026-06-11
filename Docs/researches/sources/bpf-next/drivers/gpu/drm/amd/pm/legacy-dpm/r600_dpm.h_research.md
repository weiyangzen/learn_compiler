# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/r600_dpm.h

Source group: `group-001582-726c86ad7e64`
Grouped report: `Docs/researches/groups/group-001582-726c86ad7e64_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/r600_dpm.h`
- Purpose: constant/enumeration header for older R600-family legacy DPM defaults and policy values.
- Important symbols/configuration: numerous default tuning constants (`R600_*_DFLT`), thermal limits, PWM modes, and enums for power levels, throttle direction, display watermark, and display gap policy.
- Dependencies: standalone macro/enum header.
- Integration role: in the provided subset it is only a shared definition file; no shown KV source includes or uses it directly.
- Risks: the large set of magic defaults has little local explanation, so misuse elsewhere would be hard to audit; thermal min/max are policy choices encoded as fixed macros.
- Study notes: relevant mainly for cross-generation comparison within `legacy-dpm`; it is not part of the KV-specific execution path shown here.
