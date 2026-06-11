# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_tcon.h

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_tcon.h`
Purpose: register/bitfield header plus the public `sun4i_tcon` and `sun4i_tcon_quirks` definitions. It encodes the TCON hardware programming surface: global control/IRQ, channel timing registers, CPU interface, LVDS analog blocks, muxing, and helper prototypes.
Dependencies/integration: included across TCON, DCLK, RGB/LVDS, and DSI code. Study notes: the quirk structure documents the main hardware variation axes (`has_channel_*`, LVDS support, mux callbacks, divider limits); many macros subtract 1 from sizes internally, so callers must pass real pixel counts.
