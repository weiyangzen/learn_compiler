# Research: sources/bpf-next/include/pcmcia/ds.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/pcmcia/ds.h`
Purpose: public 16-bit PCMCIA driver-facing core API; defines `struct pcmcia_driver`, `struct pcmcia_device`, CIS/config helpers, resource indices, and enable/request flows. Important symbols: `pcmcia_register_driver()`, `module_pcmcia_driver()`, `pcmcia_request_io/irq/window()`, `pcmcia_enable_device()`, `pcmcia_disable_device()`, config flags like `CONF_ENABLE_*`, tuple/config parsing APIs, and resource slots `PCMCIA_IOPORT_*` / `PCMCIA_IOMEM_*`. Dependencies/integration: sits above socket-layer types from `pcmcia/ss.h`, embeds `struct device`, and is the contract used by 16-bit card drivers; risks are bitfield/state misuse (`_irq/_io/_win/_locked`, suspend flags), manual resource lifetime handling, and fuzzy matching via `allow_func_id_match`; study note: trace probe/remove plus enable/disable order and map macros back to socket-layer `MAP_*`/config register presence bits.
