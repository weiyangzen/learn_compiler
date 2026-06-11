# Research: sources/bpf-next/drivers/pcmcia/bcm63xx_pcmcia.c

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pcmcia/bcm63xx_pcmcia.c`
Purpose: Broadcom BCM63xx socket driver implementing PCMCIA/CardBus status, reset, mapping, and polling. Important symbols: `struct bcm63xx_pcmcia_socket` from the local header; low-level register helpers `pcmcia_readl()`/`pcmcia_writel()`; `__get_socket_status()` performs voltage-sense/card-type detection using `vscd_to_cardtype`; `bcm63xx_pcmcia_set_socket()` toggles reset and remembers requested state; probe wires static resources, ioremaps register/IO windows, programs timing registers, and registers a `pcmcia_socket`. Dependencies: platform resources, Broadcom register headers, GPIO ready signal, PCMCIA core ops, optional fake CardBus PCI driver under `CONFIG_CARDBUS`. Integration role: bridges BCM63xx hardware into the generic PCMCIA socket API, using polling rather than interrupts to feed `pcmcia_parse_events()`. Risks/study notes: power control is not implemented in hardware and is always reported as on; card-type detection is timing-sensitive and depends on VS/CD pin manipulation; remove path does not call `pcmcia_unregister_socket()`, so lifetime assumptions deserve scrutiny when comparing with other socket drivers.
