# Research: sources/bpf-next/drivers/gpu/drm/aspeed/aspeed_gfx_out.c

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/aspeed/aspeed_gfx_out.c`
- Purpose: creates the single connector for the ASPEED GFX driver.
- Important symbols: `aspeed_gfx_get_modes()` returns synthetic modes up to `800x600`; connector funcs are standard atomic helper wrappers.
- Dependencies/integration: paired with the simple display pipe in `aspeed_gfx_crtc.c`; no EDID/I2C path is present.
- Risks/study notes: connector type is `DRM_MODE_CONNECTOR_Unknown` and polling is disabled, so this is a very static output model. `dpms` is assigned directly, reflecting older DRM connector fields.
