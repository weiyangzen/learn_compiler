# Research: sources/bpf-next/drivers/usb/fotg210/Kconfig

Source group: `group-003412-80c6ed1359e2`
Grouped report: `Docs/researches/groups/group-003412-80c6ed1359e2_research.md`

## `sources/bpf-next/drivers/usb/fotg210/Kconfig`
- Purpose: configuration surface for the Faraday FOTG210 dual-role driver and its host/peripheral subdrivers.
- Important symbols/configuration: `CONFIG_USB_FOTG210`, `CONFIG_USB_FOTG210_HCD`, `CONFIG_USB_FOTG210_UDC`; depends on USB or gadget presence, DMA/IOMEM, and Gemini or `COMPILE_TEST`; selects `MFD_SYSCON`.
- Dependencies: Kconfig symbols for USB core, gadget core, architecture, DMA, and syscon.
- Integration role: lets builds include only the dual-role wrapper, or wrapper plus host and/or gadget implementations.
- Risks: host and gadget options have different dependency formulas (`USB=y || USB=USB_FOTG210`, similar for gadget), so unusual tristate combinations matter.
- Study notes: the help text makes clear the UDC side is limited, at least in this visible text, to bulk transfer support.
