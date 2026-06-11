# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-sharp-lq101r1sx01.c

Source group: `group-001765-f4012022e965`
Grouped report: `Docs/researches/groups/group-001765-f4012022e965_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-sharp-lq101r1sx01.c`
- Purpose: dual-link Sharp LQ101R1SX01 driver for a large 2560x1600 DSI panel, using one DSI link for generic register programming and both links for split-frame addressing.
- Important symbols: `sharp_panel_write()` performs 16-bit-offset generic writes plus a DCS NOP handshake; `sharp_setup_symmetrical_split()` partitions the frame into left/right column address windows; `sharp_wait_frames()` derives delays from refresh rate rather than fixed milliseconds.
- Control flow: `probe()` only instantiates a DRM panel on the primary interface when a `link2` phandle resolves to the secondary DSI device; `prepare()` powers the panel, exits sleep on link1, writes vendor registers for left-right mode and command mode, sets pixel format, programs symmetric split across both links, then enables display; `unprepare()` turns display off, enters sleep, waits, and cuts power.
- Dependencies/integration role: requires a linked secondary `mipi_dsi_device`, single `power` regulator, optional backlight via `drm_panel_of_backlight()`, and the OF compatible `sharp,lq101r1sx01`.
- Risks/study notes: only `link1` receives some critical vendor writes and DCS display commands, so the split-host contract must match panel expectations; `sharp_wait_frames()` warns and returns if asked to wait more than one second worth of frames, but its integer math also assumes a nonzero refresh rate from `default_mode`; comments explicitly admit only left-right split is supported.
