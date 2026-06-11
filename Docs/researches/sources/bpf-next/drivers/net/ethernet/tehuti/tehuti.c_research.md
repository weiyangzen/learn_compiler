# Research: sources/bpf-next/drivers/net/ethernet/tehuti/tehuti.c

Source group: `group-002664-3750faa6247f`
Grouped report: `Docs/researches/groups/group-002664-3750faa6247f_research.md`

## `sources/bpf-next/drivers/net/ethernet/tehuti/tehuti.c`
- Purpose: legacy Tehuti PCI 10G NIC driver implementing probe/remove, firmware loading, register reset/startup, RX/TX FIFO management, NAPI/IRQ handling, VLAN filtering, multicast configuration, and ethtool hooks.
- Important symbols: PCI entrypoints `bdx_probe`/`bdx_remove`; runtime open/close `bdx_open`/`bdx_close`; ring plumbing `bdx_fifo_init`, `bdx_rx_init`, `bdx_rx_alloc_skbs`, `bdx_rx_receive`, `bdx_tx_init`, `bdx_tx_transmit`, `bdx_tx_cleanup`; firmware path `bdx_fw_load`; netdev/ethtool registration via `bdx_netdev_ops` and `bdx_set_ethtool_ops`.
- Dependencies/integration: depends entirely on `tehuti.h` for descriptors/registers/macros; uses PCI DMA APIs, request_firmware, NAPI, VLAN HW accel, and legacy `ndo_siocdevprivate` raw-register access.
- Risks: the datapath is fully hand-rolled around coherent FIFOs plus explicit wrap-copy logic, so boundary bugs are plausible; firmware is injected through TX descriptors and synchronized with a device semaphore; `bdx_siocdevprivate` exposes privileged raw MMIO reads/writes; reset/open paths are invasive and restart the device on MTU/ring changes.
- Study notes: the long opening comments accurately describe the hardware contract; follow RXF/RXD and TXD/TXF pairs together with `rxdb`/`txdb` ownership rules, because most later code is bookkeeping around that model.
