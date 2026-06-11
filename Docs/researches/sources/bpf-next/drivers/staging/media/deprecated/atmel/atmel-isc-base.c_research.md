# Research: sources/bpf-next/drivers/staging/media/deprecated/atmel/atmel-isc-base.c

Source group: `group-003333-17a39a797ab7`
Grouped report: `Docs/researches/groups/group-003333-17a39a797ab7_research.md`

## `sources/bpf-next/drivers/staging/media/deprecated/atmel/atmel-isc-base.c`
Core ISC/XISC implementation shared by SAMA5D2 and SAMA7G5: vb2 queueing/streaming, format negotiation, pipeline and DMA setup, histogram-driven auto white balance, V4L2 control handling, async subdevice binding, interrupt handling, and regmap-field pipeline initialization. Dependencies are extensive: regmap, runtime PM, V4L2 subdev/vb2/controls, DMA-contig, async notifiers, plus SoC callbacks populated in `struct isc_device`; integration role is the reusable engine behind both platform drivers. Study notes: understand `fmt_config`, `bits_pipeline`, AWB histogram flow, and `isc_try_fmt()`’s sensor-vs-controller selection; risks include complex concurrency between IRQ/DMA/AWB work, many product callback hooks, and state reset subtleties when switching sensor formats.
