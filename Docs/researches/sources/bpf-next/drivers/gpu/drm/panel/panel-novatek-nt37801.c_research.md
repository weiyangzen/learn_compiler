# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt37801.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt37801.c`
- Purpose: DRM driver for an NT37801/NT37810 AMOLED panel that always operates with DSC compression and internal DCS backlight.
- Important symbols/config: `struct novatek_nt37801` embeds a `drm_dsc_config`; supplies are fixed as `vddio`, `vci`, `vdd`; `novatek_nt37801_switch_page()` wraps the vendor page protocol.
- Dependencies/integration: Relies on `drm_dsc_pps_payload_pack()`, `mipi_dsi_picture_parameter_set()`, and `mipi_dsi_compression_mode()` after panel init. Uses `devm_regulator_bulk_get_const()` and registers its own backlight.
- Risks: DSC is unconditional; any host or panel mismatch would fail at attach or prepare time. The code enables compression only after panel-on commands, so sequencing against host expectations is a key integration point.
- Study notes: `probe()` wires `dsi->dsc` and fills in slice geometry (`slice_width=720`, two slices over 1440px). `prepare()` is the critical path: regulators -> reset -> init script -> PPS transmit -> compression enable -> settle delay.
