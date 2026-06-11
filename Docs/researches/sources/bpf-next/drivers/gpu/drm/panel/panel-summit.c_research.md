# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-summit.c

Source group: `group-001766-ee554137a3d6`
Grouped report: `Docs/researches/groups/group-001766-ee554137a3d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-summit.c`
- Purpose: minimal MIPI DSI panel driver for Apple “Summit”, focused almost entirely on fixed mode advertisement and DCS brightness control.
- Important symbols/configuration: `struct summit_data` just stores DSI, a backlight device, and a DRM panel. `summit_mode` is a fixed non-desktop mode with an unusually narrow `hdisplay` of `60` and tall `vdisplay` of `2008`.
- Core behavior: `summit_get_modes()` marks the connector non-desktop and returns the fixed mode via `drm_connector_helper_get_modes_fixed()`. There is no explicit prepare/enable/disable panel sequence.
- Dependencies/integration: DSI attach, device property `max-brightness`, devm backlight registration, and PM hooks that blank on suspend and restore brightness on resume.
- Integration role: essentially a brightness bridge around a panel assumed to be otherwise self-managed or already initialized.
- Risks/study notes: absence of reset, regulator, or sleep sequencing means this driver relies on platform/firmware state; runtime behavior is almost entirely `mipi_dsi_dcs_set_display_brightness()`; the odd fixed geometry is worth cross-checking when studying consumers.
