# Research: sources/bpf-next/include/linux/smsc911x.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/smsc911x.h`
- Purpose: platform-data contract for the `smsc911x` Ethernet MAC/PHY driver on non-DT/board-file style systems.
- Important symbols: `struct smsc911x_platform_config` carries IRQ polarity/type, bus `shift`, `flags`, `phy_interface`, and an optional `mac[ETH_ALEN]`. Flags select 16/32-bit bus mode, internal vs external PHY, MAC persistence, and software FIFO byte swapping.
- Dependencies/integration: depends on `linux/phy.h` for `phy_interface_t` and `linux/if_ether.h` for `ETH_ALEN`; intended to be attached through `platform_device.dev.platform_data`.
- Risks/study notes: `SMSC911X_SWAP_FIFO` is explicitly a workaround for endian/bus-routing faults, so it is easy to misuse. `USE_16BIT` and `USE_32BIT` look mutually exclusive in practice, but the header does not enforce that.
