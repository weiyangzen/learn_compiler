# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dpia.h

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dpia.h`
- Purpose: declarations for DPIA HWSS access plus small mode constants.
- Important symbols: `DIG_SST_MODE`, `DIG_MST_MODE`, `get_dpia_link_hwss`, `can_use_dpia_link_hwss`.
- Dependencies: includes `link_hwss.h`.
- Integration role: lets the rest of link code treat DPIA as another `link_hwss` backend while preserving DPIA-specific dig mode values.
- Risks: the `DIG_MST_MODE` literal `5` is non-obvious and hardware-specific.
- Study notes: this header is intentionally thin because implementation largely reuses DIO entry points.
