# Research: sources/bpf-next/include/linux/mfd/davinci_voicecodec.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/davinci_voicecodec.h`
Purpose: shared interface for TI DaVinci voice codec MFD support, covering register offsets, control/interrupt bitfields, subdevice enumeration, and top-level device state. Important symbols: register offsets like `DAVINCI_VC_CTRL`, `DAVINCI_VC_RFIFO/WFIFO`, control masks for reset/data width/FIFO enable, interrupt masks, `enum davinci_vc_cells`, `struct davinci_vcif`, and `struct davinci_vc` holding clock, MMIO base, regmap, MFD cells, and DMA metadata. Dependencies/integration: depends on `bits.h`, `mfd/core.h`, and kernel device/regmap types; intended to expose VCIF and codec children from one parent. Risks/study notes: the header provides register semantics but no helper APIs, so callers manipulate raw bits directly; FIFO/data-format settings are easy to couple incorrectly with DMA configuration since both live in the shared parent struct.
