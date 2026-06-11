# Research: sources/bpf-next/drivers/media/i2c/st-mipid02.c

Source group: `group-002150-7960fb47cc5b`
Grouped report: `Docs/researches/groups/group-002150-7960fb47cc5b_research.md`

## `sources/bpf-next/drivers/media/i2c/st-mipid02.c`
Purpose: Modern V4L2 bridge driver for the ST MIPID02 CSI-2 to parallel converter. It parses DT endpoints, powers the bridge with regulators/clock/reset GPIO, configures CSI lane/polarity/timing, and forwards streams from an async-bound upstream sensor.

Important symbols/configuration: `struct mipid02_dev` holds endpoint descriptions, async notifier state, remote subdevice linkage, runtime-PM resources, and a small register shadow block `r`. Format helpers `bpp_from_code()`, `data_type_from_code()`, `serial_to_parallel_code()`, and `get_fmt_code()` normalize supported CSI codes and parallel output codes. `mipid02_configure_from_rx()` derives lane enable/polarity/swap configuration and calls `mipid02_configure_from_rx_speed()`, which computes `clk_lane_reg1` timing from upstream link frequency via `v4l2_get_link_freq()`. `mipid02_enable_streams()` builds and writes the full bridge register set, then enables the upstream source stream; `disable_streams()` reverses that. `mipid02_parse_rx_ep()` and `mipid02_parse_tx_ep()` read DT graph endpoints and register async matching.

Dependencies/integration: Strongly depends on CCI/regmap helpers, V4L2 async notifier/subdev state, fwnode endpoint parsing, runtime PM, regulators, and DT graph bindings. It sits between a MIPI sensor and a downstream parallel receiver in the media graph.

Risks/study notes: Only sink pad 0 is supported; sink 1 exists structurally but is rejected. Link-frequency retrieval is mandatory and failure is fatal. Lane mapping support is constrained: clock lane must be physical lane 0 and only limited data-lane swapping is handled. This file is a good reference for modern bridge-driver patterns: active-state formats, async graph binding, and stream-enabled pad ops.
