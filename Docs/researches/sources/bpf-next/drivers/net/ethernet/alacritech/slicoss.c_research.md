# Research: sources/bpf-next/drivers/net/ethernet/alacritech/slicoss.c

Source group: `group-002383-4a9fb90dce08`
Grouped report: `Docs/researches/groups/group-002383-4a9fb90dce08_research.md`

## `sources/bpf-next/drivers/net/ethernet/alacritech/slicoss.c`
- Full Alacritech PCI Ethernet driver without the card’s acceleration features: firmware loading, EEPROM/MAC discovery, RX/TX/status queue management, interrupt/NAPI processing, link handling, ethtool, and probe/remove.
- Important symbols: queue helpers (`slic_next_queue_idx`, `slic_get_free_*`), UPR queueing for async card requests, RX/TX completion handlers, firmware loaders, EEPROM checksum/validation/read path, `slic_init_iface()`, `slic_open()/close()/xmit()`, and PCI probe/remove.
- Dependencies: `slic.h`, firmware loader, PCI/DMA APIs, NAPI, MII definitions, CRC32, coherent and pool DMA allocations, and ethtool/netdev core.
- Integration role: monolithic network driver for Mojave/Oasis adapters, with internal firmware bootstrapping before normal netdevice registration and runtime queue operation.
- Risks/study notes: firmware format parsing is manual and size-sensitive; RX buffer alignment requirements are strict; UPR completion ordering depends on the software queue mirroring hardware async requests; several init/open paths reload firmware, so failures can happen long before traffic starts.
