# Research: sources/bpf-next/drivers/net/ethernet/via/via-velocity.h

Source group: `group-002672-f05646bebfab`
Grouped report: `Docs/researches/groups/group-002672-f05646bebfab_research.md`

## `sources/bpf-next/drivers/net/ethernet/via/via-velocity.h`
- Purpose: hardware ABI header for the VIA Velocity driver, defining register layout, bitfields, descriptor formats, option enums, driver-private structures, and many register/MII helper macros.
- Important symbols: `struct mac_regs` overlays the 256-byte device register block; `struct rx_desc`/`struct tx_desc` define the DMA descriptor ABI; `struct velocity_info` is the driver’s private state contract shared with `via-velocity.c`.
- Dependencies/integration: the header assumes Linux networking, VLAN, skb, DMA, and MII types/macros are already available in the including translation unit. It also exposes inline helpers such as `velocity_get_ip`, `velocity_update_hw_mibs`, and `init_flow_control_register`.
- Risks: many helper macros perform read-modify-write MMIO or MDIO operations with side effects; consumers must understand ordering and serialization. Descriptor ownership uses little-endian encoded fields (`cpu_to_le16`), unlike the Tsi108 header’s big-endian model.
- Study notes: this file is effectively the hardware programming manual encoded as C. When reading `via-velocity.c`, most “magic” register writes resolve here, especially CAM, WOL, MII, ISR/IMR, queue control, and PHY-ID handling.
