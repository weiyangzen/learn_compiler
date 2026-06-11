# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-raydium-rm692e5.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-raydium-rm692e5.c`
- Purpose: Generated DRM driver for a DSC-only RM692E5 AMOLED panel with 1224x2700@90 Hz mode and DCS backlight support.
- Important symbols/config: `struct rm692e5_panel` embeds `drm_dsc_config`; `rm692e5_on()` is a fixed vendor generic-write script; prepare later sends PPS and enables compression with `mipi_dsi_compression_mode_ext_multi()`.
- Dependencies/integration: Uses three regulators (`vddio`, `dvdd`, `vci`), reset GPIO, internal backlight device, and unconditional DSC attachment through `dsi->dsc`.
- Risks: Like other generated smartphone panel drivers, correctness depends on precise sequencing between panel init, PPS transmission, compression enable, and a final refresh-rate register write. The comment notes a missing `slice_per_pkt` handling.
- Study notes: DSC config is single-slice across full width (`slice_width = 1224`), which is notable. After compression is enabled, the driver flips register `0xbd` under page `0xfe=0x40` to select 90 Hz.
