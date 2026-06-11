# Research: sources/bpf-next/drivers/media/platform/nxp/imx8mq-mipi-csi2.c

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx8mq-mipi-csi2.c`
Purpose: V4L2 subdevice driver for the i.MX8MQ/i.MX8QXP/i.MX8ULP MIPI CSI-2 receiver, covering PHY/GPR programming, format passthrough, async sensor binding, runtime/system PM, and optional interconnect bandwidth control.

Important symbols/configuration: `struct csi_state` stores MMIO, clocks, reset/regulator, notifier, lane config, and PM state bits; `imx8mq_data` and `imx8qxp_data` select SoC-specific PHY enable/disable sequences; `imx8mq_mipi_csi_calc_hs_settle()` derives `hs_settle` from sensor link frequency and escape clock period; `imx8mq_mipi_csi_s_stream()` brackets stream start/stop with runtime PM and source-subdev `s_stream`; `imx8mq_mipi_csi_async_register()` parses endpoint data lanes and binds the remote source subdev.

Dependencies/integration: Talks to upstream sensor subdev through async notifier and media links, uses reset/clk/regmap/regulator/ICC subsystems, and exposes a simple sink/source format propagation model with no transcoding.

Risks: `hs_settle` depends on correct `link_freq` reporting and exact lane mapping; only monotonic lane numbering is accepted. PM state uses manual bit flags (`ST_POWERED`, `ST_STREAMING`, `ST_SUSPENDED`), so ordering bugs could produce mismatched software/hardware state. The source format is always mirrored from sink, so any downstream expectation of conversion is invalid.

Study notes: Separate the generic receiver CSR programming (`CSI2RX_*`) from SoC-specific PHY/GPR enable paths; that split explains why `plat_data` has `enable/disable/use_reg_csr`.
