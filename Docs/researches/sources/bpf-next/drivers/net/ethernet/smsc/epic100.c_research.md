# Research: sources/bpf-next/drivers/net/ethernet/smsc/epic100.c

Source group: `group-002650-e30173178b91`
Grouped report: `Docs/researches/groups/group-002650-e30173178b91_research.md`

## `sources/bpf-next/drivers/net/ethernet/smsc/epic100.c`
- **Purpose:** PCI driver for SMSC/SMC EPIC/100 (83c170/83c175) Fast Ethernet controllers, with descriptor-ring DMA, MII management, NAPI receive path, ethtool support, and PM hooks.
- **Important symbols/config:** module params `debug`, `options`, `full_duplex`, `rx_copybreak`; ring sizes `TX_RING_SIZE=256`, `RX_RING_SIZE=256`; `epic_private`, `epic_{tx,rx}_desc`; `pci_id_tbl`/`epic_pci_tbl`; `EpicNapiEvent`; `netdev_ethtool_ops`.
- **Dependencies:** Linux PCI/netdevice/NAPI/MII/ethtool/DMA APIs; direct I/O register access through `er*`/`ew*`; MII and EEPROM helpers are private to the driver.
- **Integration role:** `epic_init_one()` handles PCI enablement, coherent ring allocation, MII scanning, MAC readout from device registers, and netdev registration. IRQ handler only acks/sorts events; bulk Tx cleanup and Rx processing are in `epic_poll()`.
- **Risks / study notes:** This is the most modern data path in the set because it uses NAPI, but it still relies on many device-specific magic writes (`GENCTL`, `TEST1`, `NVCTL`). Multicast filtering is effectively disabled by comment-noted chip behavior, so all-multicast fallback matters. Descriptor endianness is intentionally host-endian with a hardware byteswap mode on big-endian hosts, which is an ABI detail worth tracing carefully.
