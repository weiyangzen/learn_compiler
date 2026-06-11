# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/dccg.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/dccg.h`
- Declares the display clock-generation/gating abstraction for DP/HDMI/DSC/DPP/root-clock control.
- Key items are enums for stream/PHY clock sources and pixel-rate division, DTO parameter structs, large register-dump structs (`dcn_dccg_reg_state`), `struct dccg`, and `dccg_funcs` covering DTO programming, clock gating, DSC enable/disable, symclk/physymclk routing, valid-pixel-rate setup, and register-state capture.
- Integration/risk notes: referenced from `resource_pool`, HWSS block steps, and clock manager flows. Risks are high hardware coupling, multiple clock domains per pipe, and ordering sensitivity between DTO/root-clock/pixel-rate operations.
