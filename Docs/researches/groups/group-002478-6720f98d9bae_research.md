## `sources/bpf-next/drivers/net/ethernet/intel/e1000/e1000_hw.h`
Purpose: central hardware contract for the legacy Intel `e1000` driver family. It defines the shared software view of MAC/PHY/EEPROM capabilities, DMA descriptor layouts, register map, bitfields, device IDs, management/flash interfaces, and the main `struct e1000_hw` state consumed by implementation files such as `e1000_hw.c`.

Important symbols/configuration:
- Type system for hardware variation: `e1000_mac_type`, `e1000_phy_type`, `e1000_eeprom_type`, `e1000_media_type`, flow control `e1000_fc_type`, bus enums, PHY diagnostic enums, and management mode `e1000_mng_mode`.
- Core state holders: `struct e1000_hw`, `struct e1000_hw_stats`, `struct e1000_phy_info`, `struct e1000_phy_stats`, `struct e1000_eeprom_info`, `struct e1000_shadow_ram`.
- Driver entry points declared here: reset/init/link/PHY/EEPROM helpers such as `e1000_reset_hw`, `e1000_init_hw`, `e1000_setup_link`, `e1000_read_phy_reg`, `e1000_read_eeprom`, `e1000_rar_set`, LED helpers, bus helpers, and management pass-through.
- DMA/ABI-critical layouts: `struct e1000_rx_desc`, `union e1000_rx_desc_extended`, `union e1000_rx_desc_packet_split`, `struct e1000_tx_desc`, `struct e1000_context_desc`, `struct e1000_data_desc`. Use of `__le16/__le32/__le64` makes wire/descriptor endianness explicit.
- Large register map beginning with `E1000_CTRL`, `E1000_STATUS`, `E1000_RCTL`, `E1000_TCTL`, descriptor ring registers, stats counters, RSS registers, wakeup/filter registers, flash/NVM registers, and a second alias layer for 82542-specific offsets.
- Configuration constants for EEPROM words, PHY registers, pause advertisement, collision distance/IPG defaults, packet sizes, ring size bounds, and timeout values.
- Macros with behavioral impact: interrupt masks `IMS_ENABLE_MASK`/`POLL_IMS_ENABLE_MASK`, frame error masks, `TBI_ACCEPT(...)`, `PHY_REG(page, reg)`, and many bit shifts/masks that encode register programming rules.

Dependencies:
- Only direct include shown is `e1000_osdep.h`, which must supply Linux/kernel portability types and I/O annotations like `__iomem`, `__le*`, `u*`, `s32`, and likely low-level register access helpers referenced by macros.
- Assumes external implementations for all declared functions and for register accessors used by `E1000_READ_REG_IO` / `E1000_WRITE_REG_IO`.

Integration role:
- This header is the shared specification boundary between the driver’s control-path logic and the NIC hardware.
- `struct e1000_hw` aggregates persistent runtime state, negotiated capabilities, EEPROM/NVM parameters, bus info, MAC addresses, flow-control settings, and feature toggles; most shared routines will mutate/read this object.
- Descriptor structs are binary layouts used by DMA rings, so they form an ABI with the device.
- Register/bit macros are the canonical source for programming reset, link, RSS, WoL, LED, PHY management, flash/NVM access, and statistics collection across multiple chip revisions.

Risks:
- Extremely high macro density and chip-generation multiplexing make misuse easy; many fields are valid only for certain MAC/PHY types.
- ABI sensitivity: descriptor structs and endianness markers must remain exact; accidental packing/layout changes would break DMA.
- Duplicate semantic overloading exists in several registers/bits depending on device family (`E1000_CTRL_*`, `E1000_STATUS_*`, `E1000_ICR_*` aliases), so code must gate behavior by `mac_type`/`phy_type`.
- 82542 compatibility aliases create alternate register offsets; missing the correct alias can program the wrong hardware address.
- EEPROM/flash/PHY constants mix several protocols (Microwire, SPI, ICH flash, MDIO/Kumeran/IGP/IFE), so maintenance requires careful hardware-family scoping.

Study notes:
- Read this file in layers: `struct e1000_hw` first, then descriptor layouts, then register families (`CTRL/STATUS`, RX/TX rings, interrupts, stats, PHY, EEPROM/flash, management).
- Track which enums and fields drive branching: `mac_type`, `phy_type`, `media_type`, `fc`, `master_slave`, `smart_speed`.
- For understanding runtime behavior, follow how implementation code uses `TBI_ACCEPT`, flow-control defaults, autoneg advertisement masks, and the 82542 register alias block.
- The most implementation-critical data structures are `struct e1000_hw` and the RX/TX descriptor definitions; the rest is mostly symbolic hardware encoding.
