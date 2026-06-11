# Research: sources/bpf-next/drivers/net/ethernet/8390/pcnet_cs.c

Source group: `group-002380-da7b47af8ae8`
Grouped report: `Docs/researches/groups/group-002380-da7b47af8ae8_research.md`

## `sources/bpf-next/drivers/net/ethernet/8390/pcnet_cs.c`
- Purpose: PCMCIA/CardBus-era NE2000-compatible driver for many card variants, supporting both remote-DMA mode and shared-memory mode, plus MII management for certain D-Link chipsets.
- Important symbols/config: module params `if_port`, `use_big_buf`, `mem_speed`, `delay_output`, `delay_time`, `use_shmem`, `full_duplex`, `hw_addr[]`; hardware tables `hw_info[]`, `pcnet_ids[]`; private state `struct pcnet_dev`; setup helpers `pcnet_try_config()`, `setup_dma_config()`, `setup_shmem_window()`.
- Dependencies: PCMCIA core (`pcmcia_*` APIs, CIS matching, firmware CIS files), 8390 core, low-level I/O and timer APIs, MII bit-banging helpers (`mdio_read/write()`), plus Linux netdev registration.
- Integration role: `module_pcmcia_driver(pcnet_driver)` probes cards, allocates an `ei` netdev with appended `pcnet_dev`, discovers MAC/quirks via memory window or PROM reads, chooses DMA vs shared-memory data path, and registers the interface.
- Risks: very large compatibility matrix and multiple probing fallbacks make behavior hardware-dependent. Shared-memory setup scribbles/test-writes memory windows. Watchdog-based interrupt recovery and PHY switching logic indicate known interrupt/link instability on some cards.
- Study notes: this file is a good map of old PCMCIA Ethernet patterns: CIS-driven matching, dynamic I/O window negotiation, vendor-specific MAC extraction, and per-card flags controlling transceiver, duplex, and memory mode.
