# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-bus.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-bus.h`
- Purpose: shared bus/subdevice definitions for IPU7 auxiliary devices.
- Important symbols: `enum ipu7_subsys`, `struct ipu7_bus_device`, `struct ipu7_auxdrv_data`, conversion macros like `to_ipu7_bus_device()`.
- Dependencies: auxiliary bus, list/IRQ/scatterlist types, boot ABI, syscom API.
- Integration role: common contract between core infrastructure, boot code, DMA code, and subsystem drivers.
- Risks: `boot_config` is typed as `struct ia_gofo_boot_config *`, so callers are implicitly tied to the primary boot-config layout.
- Study notes: `auxdrv_data` is the hook by which buttress IRQ dispatch reaches subsystem-specific ISR logic.
