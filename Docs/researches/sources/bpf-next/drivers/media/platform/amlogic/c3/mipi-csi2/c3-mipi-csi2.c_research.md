# Research: sources/bpf-next/drivers/media/platform/amlogic/c3/mipi-csi2/c3-mipi-csi2.c

Source group: `group-002179-dc943e173624`
Grouped report: `Docs/researches/groups/group-002179-dc943e173624_research.md`

## `sources/bpf-next/drivers/media/platform/amlogic/c3/mipi-csi2/c3-mipi-csi2.c`
- Purpose: V4L2 bridge subdevice for the C3 CSI-2 receiver. It configures the analog PHY, digital PHY, and host controller based on the attached sensor bus and negotiated link frequency.
- Important symbols/config: Submodule-tagged register encoding via `CSI2_REG_A/D/H()`. `c3_mipi_csi_cfg_dphy()` computes `THS_SETTLE` from lane rate and programs many timing constants. `c3_mipi_csi_start_stream()` derives `lane_rate = 2 * link_freq` using `v4l2_get_link_freq()` and rejects rates above `1.5 GHz`. `c3_mipi_csi_async_register()` parses the local CSI-2 endpoint into `csi->bus`.
- Dependencies/integration: Uses the async notifier to bind an upstream sensor on the sink pad; on stream enable it powers clocks, configures PHY/host, then forwards streaming upstream. Downstream it presents a source pad for the MIPI adapter.
- Risks/study notes: `c3_mipi_csi_enable_streams()` also ignores the return from `pm_runtime_resume_and_get()` and ignores the return from `c3_mipi_csi_start_stream()`, so failures in link-frequency retrieval or lane-rate validation do not stop upstream stream enable. Lane mapping is hardcoded 1:1, and host lane count is written as `num_data_lanes - 1`, matching hardware encoding but worth remembering when debugging.
