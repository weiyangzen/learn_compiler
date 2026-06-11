# Research: sources/bpf-next/drivers/net/ethernet/apple/bmac.c

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/apple/bmac.c`
- Purpose: PowerMac BMAC Ethernet driver using `macio` resources plus two DBDMA engines for RX/TX. It owns probe/open/close, chip init, MIF/SROM access, interrupt handling, multicast programming, and timeout recovery.
- Important symbols: `struct bmac_data` is the driver state; `N_RX_RING`/`N_TX_RING`, `RX_BUFLEN`, `TX_TIMEOUT` size the software/DMA rings; `dbdma_*` helpers abstract big-endian DBDMA register access; `bmac_probe`, `bmac_open`, `bmac_close`, `bmac_output`, `bmac_rxdma_intr`, `bmac_txdma_intr`, `bmac_misc_intr` are the main control/data paths.
- Dependencies/integration: depends on `bmac.h` register definitions, PowerMac `macio`/`pmac_call_feature`, OF properties for MAC address, Linux netdev/ethtool APIs, and old PowerPC DMA helpers like `virt_to_bus`/`bus_to_virt`. It registers as a `macio_driver` matched by OF names.
- Risks: `bmac_verify_checksum()` is effectively a stub and always returns success; TX timeout infrastructure is mostly dormant (`bmac_set_timeout()` is not used in the normal TX path); queued SKBs in `bp->queue` are not explicitly drained in `bmac_close()`; the driver uses legacy non-DMA-API address translation and many direct timing/MMIO assumptions.
