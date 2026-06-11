# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_oldi.c

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_oldi.c`
- Purpose: dedicated OLDI/LVDS bridge driver layered on top of TIDSS for newer DT-described transmitters.
- Important symbols/config: `struct tidss_oldi` tracks link type, chosen bus format, companion transmitter, parent VP, serial clock, and syscon regmap; `oldi_bus_formats[]` maps output LVDS bus formats to internal DSS input formats and register encoding; `get_oldi_mode()` infers single/dual/clone topology from DT links.
- Dependencies/integration: plugs into DRM bridge atomic hooks, sets `tidss->is_ext_vp_clk[parent_vp]`, calls `tidss_configure_oldi()/tidss_disable_oldi()`, and uses syscon power control registers from `tidss_oldi.h`.
- Risks/study notes: clone mode is explicitly rejected despite partial config code; bridge creation skips secondary dual-link OLDI nodes and never exposes them as DRM bridges; mode validation only checks serial-clock roundability; DT topology parsing is the central study area.
