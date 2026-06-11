# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-startek-kd070fhfid015.c

Source group: `group-001766-ee554137a3d6`
Grouped report: `Docs/researches/groups/group-001766-ee554137a3d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-startek-kd070fhfid015.c`
- Purpose: DSI DRM panel driver for the Startek KD070FHFID015 panel with DCS backlight support and external enable/reset GPIO sequencing.
- Important symbols/configuration: `struct stk_panel` stores the fixed mode, two supplies (`iovcc`, `power`), `enable_gpio`, `reset_gpio`, and a DSI-backed backlight device.
- Core behavior: `stk_panel_prepare()` performs a staged power-up: assert reset low, enable `iovcc`, then `power`, toggle `enable_gpio`, release reset, call `stk_panel_init()` (soft reset, sleep out, interface register programming, brightness, pixel format, address window), then `stk_panel_on()`.
- Dependencies/integration: MIPI DSI video/LPM mode, backlight registered with DCS brightness ops, OF backlight not used because the driver creates its own backlight device.
- Display programming: after generic sleep-out, the driver writes custom registers `DSI_REG_MCAP`, `DSI_REG_IS`, `DSI_REG_IIS`, `DSI_REG_CTRL`, then standard DCS brightness/pixel format/address commands.
- Risks/study notes: power-down path sets `enable_gpio` high after disabling regulators, so GPIO polarity must match board design; prepare path uses individual regulator consumers instead of bulk enable despite storing a bulk array; mode and init sequence are fixed, so variant reuse is limited.
