# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_type.h

Source group: `group-002523-0bcc00066040`
Grouped report: `Docs/researches/groups/group-002523-0bcc00066040_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_type.h`
- Purpose: central hardware contract header for the `ixgbe` driver family. It combines PCI device IDs, register offsets, bit masks, descriptor formats, firmware/NVM protocol structs, per-generation register indirection, enums, operation vtables, and the top-level `struct ixgbe_hw`.
- Important symbols/configuration: `IXGBE_BY_MAC()` and `mvals` abstract per-MAC register/address differences; `union ixgbe_adv_tx_desc`, `union ixgbe_adv_rx_desc`, and `struct ixgbe_adv_tx_context_desc` define DMA descriptor layout; `struct ixgbe_mac_operations`, `ixgbe_phy_operations`, `ixgbe_eeprom_operations`, `ixgbe_link_operations` form the driver’s polymorphic dispatch layer; `struct ixgbe_hw` aggregates MAC/PHY/NVM/bus/mailbox state plus E610 ACI/flash capability state; enums such as `ixgbe_mac_type`, `ixgbe_phy_type`, `ixgbe_media_type`, `ixgbe_fc_mode`, `ixgbe_link_speed` drive feature selection.
- Dependencies: kernel integer/endian types, `mdio_if_info`, `net_device`, Intel firmware logging types, and E610-specific types pulled from `ixgbe_type_e610.h`. Many constants assume Linux macros like `BIT`, `GENMASK`, `FIELD_GET`.
- Integration role: every chip-specific file plugs into this API surface by filling op tables and a per-chip `mvals` table. Register access helpers elsewhere can stay generic because offsets/bit meanings are centralized here.
- Risks: this file is ABI-sensitive for hardware and firmware interaction, so layout, packing, and endian annotations matter. It also mixes multiple generations in one namespace, with overlapping or repeated definitions (`IXGBE_MII_AUTONEG_VENDOR_PROVISION_1_REG`, related clause 22/28 constants appear twice), increasing copy/paste drift risk. Some bit definitions intentionally overlap by feature context, so misuse can silently decode the wrong meaning.
- Study notes: read this file by layers: `mvals` indirection, operation tables, top-level `ixgbe_hw`, then the descriptor and mailbox/firmware structs. For behavior questions, map a function’s register usage back here first.
