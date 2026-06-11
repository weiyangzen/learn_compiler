# Research: sources/bpf-next/drivers/ssb/bridge_pcmcia_80211.c

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/ssb/bridge_pcmcia_80211.c`
- Purpose: PCMCIA-to-SSB bridge for Broadcom 43xx cards.
- Important symbols: `ssb_host_pcmcia_tbl`, `ssb_host_pcmcia_probe/remove`, optional PM hooks, and `ssb_host_pcmcia_init/exit`.
- Dependencies/integration: allocates `struct ssb_bus`, requests/mapps PCMCIA window 2, enables the PCMCIA device, then calls `ssb_bus_pcmciabus_register`; init/exit are invoked from SSB core module init/exit rather than `module_pcmcia_driver`.
- Configuration role: built only under `CONFIG_SSB_PCMCIAHOST`.
- Risks: probe has multiple staged resource steps and manual unwind; IRQ presence is mandatory (`if (!dev->irq)` aborts). Registration failure after enabling the device must unwind correctly to avoid stale mappings.
- Study notes: useful as the reference host-transport entrypoint for non-PCI SSB discovery.
