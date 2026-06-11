# Research: sources/bpf-next/drivers/media/platform/renesas/rcar-csi2.c

Source group: `group-002202-7d4f2e6b5ce8`
Grouped report: `Docs/researches/groups/group-002202-7d4f2e6b5ce8_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rcar-csi2.c`
- Purpose: V4L2 subdevice driver for Renesas R-Car MIPI CSI-2 receivers across multiple SoC generations, handling PHY bring-up, lane configuration, DT parsing, async sensor binding, and media graph exposure toward VIN or ISP.
- Important symbols: `struct rcar_csi2` is the runtime state; `struct rcar_csi2_info` is the per-SoC ops/config table; `rcsi2_start_receiver_gen3()`, `rcsi2_start_receiver_v4h()`, and `rcsi2_start_receiver_v4m()` implement generation-specific startup; `rcsi2_calc_mbps()` derives PHY speed from remote link frequency; `rcsi2_parse_v4l2()` validates D-PHY/C-PHY lane topology from firmware.
- Configuration/data: the file is dominated by register definitions and SoC-specific lookup tables for PHY programming (`phtw_mbps_*`, `hsfreqrange_*`, `cphy_setting_table_r8a779g0`). `rcar_csi2_formats[]` maps media bus codes to CSI-2 datatypes and bits-per-pixel for fallback bandwidth calculation.
- Dependencies/integration: uses V4L2 async notifier, media controller pads/links, runtime PM, reset control, DT graph endpoints, and remote subdev `get_mbus_config` / stream enable ops. `use_isp` switches topology from 1 sink + 4 source pads (VIN routing) to 1 sink + 1 source pad (ISP).
- Integration role: this is the bridge between CSI-2 sensors and downstream Renesas blocks. It programs VC-to-output-channel selection (`VCDT/VCDT2`) for VIN-facing variants and handles lane/PHY mode selection for Gen3/Gen4 ISP-facing variants.
- Risks: much of the PHY setup is opaque “magic value” programming from datasheets; wrong Mbps/lane interpretation can silently misprogram the PHY. Restart-on-error in IRQ thread is coarse and assumes the upstream subdev can be re-enabled cleanly. Stream handling only accepts `source_streams_mask == 1`, so multi-stream CSI-2 support is intentionally absent.
- Study notes: trace the startup path from `rcsi2_enable_streams()` → `rcsi2_start()` → generation-specific receiver start. The `rcar_csi2_info` tables are the main dispatch point for SoC behavior.
