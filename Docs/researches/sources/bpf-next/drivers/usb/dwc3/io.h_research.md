# Research: sources/bpf-next/drivers/usb/dwc3/io.h

Source group: `group-003412-80c6ed1359e2`
Grouped report: `Docs/researches/groups/group-003412-80c6ed1359e2_research.md`

## `sources/bpf-next/drivers/usb/dwc3/io.h`
- Purpose: MMIO read/write wrappers for DWC3 with trace instrumentation and offset translation from documented xHCI-relative addresses into the mapped globals window.
- Important symbols/configuration: `dwc3_readl()` and `dwc3_writel()`.
- Dependencies: `linux/io.h`, `trace.h`, `debug.h`, `core.h`.
- Integration role: all DWC3 register access should route through here so tracing sees consistent addresses and the globals-offset adjustment stays centralized.
- Risks: correctness depends on `dwc->regs` being mapped from `DWC3_GLOBALS_REGS_START`; any alternate mapping scheme would break the offset subtraction.
- Study notes: this is the reason many callers use raw documented offsets without manual base adjustment.
