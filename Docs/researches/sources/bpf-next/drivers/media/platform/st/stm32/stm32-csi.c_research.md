# Research: sources/bpf-next/drivers/media/platform/st/stm32/stm32-csi.c

Source group: `group-002216-76e4cbfd1847`
Grouped report: `Docs/researches/groups/group-002216-76e4cbfd1847_research.md`

## `sources/bpf-next/drivers/media/platform/st/stm32/stm32-csi.c`
- Purpose: V4L2 subdev driver for STM32 CSI-2 receiver/bridge hardware, including D-PHY setup, lane mapping, virtual channel control, and async connection to an upstream sensor.
- Important symbols: large register/bitfield block; `stm32_csi_formats[]` maps media-bus codes to CSI datatype/input-format/bpp; `snps_stm32mp25[]` is the PHY tuning table keyed by Mbps. Runtime entry points are `stm32_csi_start`, `stm32_csi_start_vc`, `stm32_csi_enable_streams`, and IRQ accounting.
- Dependencies: clocks, regulators, reset, runtime PM, media controller async notifier, MIPI CSI-2/V4L2 subdev APIs, and remote sensor link-frequency reporting.
- Integration role: sits between a remote CSI-2 source and downstream media entities. It configures PHY/lane merger state from DT and link frequency, exposes sink/source pads, and creates an immutable pad link to the remote subdev when bound.
- Risks: PHY programming is highly hardware-specific and encoded as raw writes/sequences; failures here are hard to debug. Stream enable assumes VC0 only. `stm32_csi_set_pad_format()` mirrors sink to source aggressively, so there is no transform flexibility. Error reporting is counter-based only; no recovery logic beyond stop/start.
- Study notes: study `stm32_csi_parse_dt()` for topology assumptions, then `stm32_csi_start()` for power/PHY bring-up, then `stm32_csi_start_vc()` for packet filtering semantics. JPEG is special-cased as “all data types”.
