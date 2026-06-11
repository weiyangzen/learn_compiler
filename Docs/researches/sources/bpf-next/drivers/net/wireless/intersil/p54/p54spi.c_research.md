# Research: sources/bpf-next/drivers/net/wireless/intersil/p54/p54spi.c

Source group: `group-002823-179c04333f3c`
Grouped report: `Docs/researches/groups/group-002823-179c04333f3c_research.md`

## `sources/bpf-next/drivers/net/wireless/intersil/p54/p54spi.c`
Purpose: SPI front-end for STLC45xx/Prism54 devices. Important symbols: low-level SPI register read/write helpers, wake/sleep handshake, firmware/eeprom request and upload, RX/TX over DMA-like SPI windows, worker-driven interrupt processing, and SPI probe/remove. Integration role: adapts the same `p54_common` firmware protocol to a synchronous SPI transport, using GPIO-managed power/IRQ and a workqueue instead of PCI rings. Risks/study notes: transport is timing-sensitive and board-specific; module-parameter GPIOs are a portability smell, firmware boot waits are heuristic, and TX completion is much simpler than PCI so failure recovery is limited.
