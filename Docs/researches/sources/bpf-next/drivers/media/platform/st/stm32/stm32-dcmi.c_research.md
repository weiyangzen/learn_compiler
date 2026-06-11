# Research: sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmi.c

Source group: `group-002216-76e4cbfd1847`
Grouped report: `Docs/researches/groups/group-002216-76e4cbfd1847_research.md`

## `sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmi.c`
- Purpose: V4L2 capture driver for STM32 DCMI, bridging an upstream subdev/sensor to a capture video node with optional crop and optional DMA-to-MDMA chaining through SRAM.
- Important symbols: `struct stm32_dcmi` owns media graph state, vb2 queue, DMA channels, crop/format state, and runtime counters. `dcmi_try_fmt`/`dcmi_set_fmt` negotiate sensor and buffer formats. `dcmi_start_streaming`, `dcmi_start_capture`, `dcmi_process_frame`, and the threaded IRQ path implement capture.
- Dependencies: V4L2 video capture/vb2/media controller async graphing, DMAengine, optional SRAM gen_pool for MDMA chaining, reset/clock/runtime PM, and upstream subdev pad ops.
- Integration role: exports a capture node linked to a discovered source pipeline, propagates formats downstream-to-upstream across media entities, configures bus polarity/BT656 sync, and converts DMA completion/interrupt state into queued capture buffers.
- Risks: the DMA/MDMA preparation path is complex and error-prone, especially SG sizing, reuse descriptors, residue interpretation, and pause/terminate sequencing. Crop logic mutates global `dcmi->crop` during try_fmt. BT656/JPEG/crop interactions are special-cased. Several paths assume upstream subdevs implement modern pad/state ops.
- Study notes: read in this order: async graph init, format tables/init, `dcmi_try_fmt`, then streaming/DMA functions. The distinction between sensor resolution (`sd_framesize`) and final buffer resolution (possibly cropped) is central.
