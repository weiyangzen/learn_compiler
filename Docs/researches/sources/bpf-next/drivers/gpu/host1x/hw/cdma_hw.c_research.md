# Research: sources/bpf-next/drivers/gpu/host1x/hw/cdma_hw.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/hw/cdma_hw.c`
Provides the SoC-agnostic-but-compiled-per-generation hardware backend for CDMA: restart opcode placement, DMA start/flush/stop, timeout restart, teardown/freeze/resume, timeout handler, and op table instances. Dependencies are register macros selected by `HOST1X_HW`, generic CDMA state, syncpoints, debug, and common MMIO wrappers. Integration role: concrete implementation behind `host1x_cdma_ops` and `host1x_pushbuffer_ops`. Risks/study notes: behavior changes materially with `HOST1X_HW` conditionals; timeout recovery touches MLOCKs, channel teardown, and syncpoint replay, so this file is the hardware half of the logic started in `cdma.c`.
