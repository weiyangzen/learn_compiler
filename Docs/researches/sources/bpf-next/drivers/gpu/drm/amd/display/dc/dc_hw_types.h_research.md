# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_hw_types.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_hw_types.h`
- Purpose: hardware-facing type universe for planes, surfaces, tiling, timing, cursor, color/gamma, writeback, histogram, and DSC programming.
- Important symbols/config: `struct dc_plane_address`, `struct dc_flip_addrs`, `struct dc_tiling_info`, `struct dc_crtc_timing`, `struct dc_dsc_config`, `struct dc_cursor_attributes`, `enum surface_pixel_format`, `enum dc_color_space`, `enum dc_pixel_encoding`; many of these are direct inputs to HW sequencer programming.
- Dependencies/integration/risk: includes `os_types.h`, `fixed31_32.h`, `signal_types.h`; it is one of the most reused headers in DC and feeds both state objects and hardware block programming. Risk is very high coupling and convention-heavy fields where unit/encoding mismatches would be hard to detect.
