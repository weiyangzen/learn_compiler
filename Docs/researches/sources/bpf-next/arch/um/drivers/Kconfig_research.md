# Research: sources/bpf-next/arch/um/drivers/Kconfig

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/Kconfig`
Purpose: Kconfig for UML character, network, PCI, and RTC drivers.

Important symbols/configuration: console/channel backends (`SSL`, `NULL_CHAN`, `PORT_CHAN`, `PTY_CHAN`, `TTY_CHAN`, `XTERM_CHAN`), default channel strings (`CON_ZERO_CHAN`, `CON_CHAN`, `SSL_CHAN`), `UML_NET_VECTOR`, `VIRTIO_UML`, `UML_RTC`, `UML_PCI*`, and `UML_SOUND`.

Dependencies/integration: many channel backends feed the generic line/channel code. `UML_NET_VECTOR` enables the vector networking stack. `UML_PCI` selects emulation prerequisites like `UML_IOMEM_EMULATION` and `UML_DMA_EMULATION`.

Risks/study notes: `NOCONFIG_CHAN` auto-enables fallback behavior if any channel types are disabled; that directly affects runtime parsing in `chan_kern.c`. `UML_PCI_OVER_VIRTIO_DEVICE_ID` defaults to invalid `-1`, so the feature can compile yet fail at probe.
