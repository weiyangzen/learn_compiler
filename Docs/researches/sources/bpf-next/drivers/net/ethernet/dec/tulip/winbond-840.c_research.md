# Research: sources/bpf-next/drivers/net/ethernet/dec/tulip/winbond-840.c

Source group: `group-002444-23d960311936`
Grouped report: `Docs/researches/groups/group-002444-23d960311936_research.md`

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/winbond-840.c`
- Purpose: standalone driver for Winbond W89c840 / Compex RL100-ATX, implemented as a Tulip-like NIC with its own register map, MDIO/EEPROM code, and ring logic.
- Important symbols: `struct netdev_private`, `w840_probe1()`, `netdev_open()`, `start_tx()`, `intr_handler()`, `netdev_rx()`, `update_link()`, `update_csr6()`, `__set_rx_mode()`. Module params include `debug`, `max_interrupt_work`, `multicast_filter_limit`, `rx_copybreak`, `options[]`, `full_duplex[]`.
- Dependencies/integration: uses `tulip.h` only for shared constants/macros such as ring sizes, descriptor bits, and `TULIP_BAR`; otherwise it is an independent PCI/net driver with its own ethtool/ioctl/PM hooks.
- Risks: explicit TX FIFO silicon bug workaround dominates queue logic (`tx_q_bytes`, `TX_BUG_FIFO_LIMIT`). The driver uses classic interrupt-driven RX/TX without NAPI and manual MII management. Suspend/resume correctness depends on careful `netif_device_present()` gating.
- Study notes: the most important architectural difference from Tulip is TX buffer splitting because buffers are limited to `< 1KB`, so ring handling and FIFO accounting are central.
