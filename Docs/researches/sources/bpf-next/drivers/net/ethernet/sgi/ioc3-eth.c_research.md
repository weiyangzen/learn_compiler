# Research: sources/bpf-next/drivers/net/ethernet/sgi/ioc3-eth.c

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sgi/ioc3-eth.c`
- Purpose: full SGI IOC3 Ethernet driver: probe/remove, MAC retrieval from NVMEM, RX/TX ring management, MDIO/MII, interrupt handling, multicast/promisc setup, and ethtool/ioctl support.
- Important symbols: `struct ioc3_private` holds MMIO regs, coherent rings, SKB arrays, indices, MII state, and timer. Probe path uses `ioc3eth_get_mac_addr()` with CRC validation of a 1-wire PROM. Core data paths are `ioc3_rx()` and `ioc3_start_xmit()`.
- Dependencies: platform device resources, `nvmem` API, IOC3 register definitions from `<asm/sn/ioc3.h>`, MII helpers, DMA APIs, and SGI bridge/XTalk-specific mapping helpers.
- Integration role: classic platform netdev driver with timer-based link/media updates and explicit ring programming into IOC3 hardware.
- Risks: several busy-wait loops on MDIO registers; RX/TX error recovery fully resets hardware and rings. TX path has split-DMA handling when data crosses a 16KB-ish boundary; the second mapping code passes `s1` as length for `d2`, which is worth auditing closely. `dev->features` and `hw_features` are not identical (`RXCSUM` only in `hw_features`).
- Study notes: receive checksum support is reconstructed in software from IOC3’s partial checksum result and only marks packets `CHECKSUM_UNNECESSARY` for IPv4 TCP/UDP non-fragments. MAC address is sourced from an external NVMEM device, not PCI config or device tree property.
