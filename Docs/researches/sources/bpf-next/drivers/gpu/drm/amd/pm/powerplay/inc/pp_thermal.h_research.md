# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/pp_thermal.h

Source group: `group-001592-4277573ad9c5`
Grouped report: `Docs/researches/groups/group-001592-4277573ad9c5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/pp_thermal.h`
- Purpose: default thermal-policy constants for SMU7-era code.
- Important symbols: `SMU7ThermalWithDelayPolicy`, `SMU7ThermalPolicy`, and `CTF_OFFSET_EDGE/HOTSPOT/HBM`.
- Dependencies: includes `power_state.h` for `PP_TemperatureRange`.
- Integration role: provides compile-time default temperature ranges and CTF offsets reused by thermal-control code.
- Risks: the arrays have only two entries and rely on positional interpretation by callers; the struct initializer omits the newer `sw_ctf_threshold` field, so it implicitly becomes zero.
