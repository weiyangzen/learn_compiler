## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

**Purpose:** Partial ABI corpus used as libabigail test data, likely for ABI diff/suppression coverage. The chunk records exported C ABI declarations from a Linux-kernel-like build: `abi-instr` entries, type graphs, struct layouts, enums, globals, function declarations, and ELF symbol IDs.

**Important visible symbols/configuration:** The XML uses 64-bit ABI metadata throughout visible `abi-instr` blocks: `address-size='64'`, `language='LANG_C89'`, `size-in-bits`, `layout-offset-in-bits`, `type-id`, and `elf-symbol-id`. It includes exported SPI APIs such as `spi_register_controller`, `spi_sync`, `spi_async`, SPMI APIs such as `spmi_controller_add`, MDIO/PHY APIs such as `mdiobus_read`, `phy_device_create`, `phy_start`, `genphy_read_status`, PPP APIs such as `ppp_register_channel`, SLHC APIs such as `slhc_compress`, and TUN helpers such as `tun_get_socket`.

**Types and ABI-sensitive layouts:** The chunk defines or references many kernel structs with explicit binary layout: `spmi_device`, `spmi_controller`, `mii_if_info`, `ethtool_cmd`, `mii_bus`, `mdio_device`, `phy_device`, `phy_driver`, `fixed_phy_status`, `ptr_ring`, `ppp_channel`, `compressor`, `slcompress`, `cstate`, USB descriptors, and a truncated `usbnet`/`usb_device` section. Bitfields are represented with bit offsets, including fields like `phy_device.is_c45`, `mii_if_info.full_duplex`, and `usbnet.can_dma_sg`.

**Dependencies/integration role:** This file is data, not executable code. It integrates with libabigail tests by providing a serialized ABI graph for comparison tooling. The visible declarations depend on type IDs defined elsewhere in the XML, so local meaning often comes from cross-references such as `type-id-8922` for `struct phy_device *` and `type-id-8869` for `struct mii_bus *`.

**Risks:** The file is highly sensitive to formatting, IDs, symbol names, offsets, and sizes. Editing one `type-id`, struct member offset, enum value, or function signature can alter ABI-diff behavior. Anonymous unions/structs, infinite arrays, bitfields, UAPI structs, and callback function pointer types are especially easy to corrupt manually.

**Study notes:** Treat this as an ABI snapshot. When reading it, follow `abi-instr path` first, then map declarations to `type-id` definitions. Function declarations expose the exported surface; `class-decl` member offsets expose binary layout. For diff-suppression tests, the interesting evidence is usually the exact changed symbol/type and whether suppression rules should ignore or report it.
