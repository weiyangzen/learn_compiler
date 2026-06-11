## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is part of a libabigail ABIXML test fixture for `test-diff-suppr`, specifically the “new” ABI side for PR25128. It records exported ABI artifacts from an Android common-mainline Linux kernel build: C ABI instructions, struct/union/enum layouts, typedefs, pointer/function types, global variables, and exported function declarations with ELF symbol IDs.

Important visible ABI areas include UFS platform helpers, SPI core, SPMI core, MII/MDIO/PHY networking, fixed PHY, TUN, and the beginning of PPP generic data. The XML captures exact ABI-relevant details: `address-size='64'`, `language='LANG_C89'`, source file paths, line/column provenance, type IDs, struct sizes, member offsets in bits, enum values, function parameter/return type IDs, and exported symbol names.

Key exported symbols visible include:

- UFS platform: `ufshcd_pltfrm_suspend`, `ufshcd_pltfrm_resume`, runtime PM callbacks, `ufshcd_get_pwr_dev_param`, `ufshcd_pltfrm_init`.
- SPI: `spi_bus_type`, SPI tracepoints, device/controller registration APIs, sync/async transfer APIs, bus locking, transfer replacement/splitting helpers, `spi_write_then_read`.
- SPMI: `spmi_device_add/remove`, register read/write variants, command helpers, controller allocation/add/remove, `__spmi_driver_register`.
- MII/PHY/MDIO: `mii_ethtool_*`, `generic_mii_ioctl`, `mdiobus_*`, `mdio_device_*`, `phy_*`, `genphy_*`, `genphy_c45_*`.
- Fixed PHY/TUN: `fixed_phy_*`, `swphy_*`, `tun_is_xdp_frame`, `tun_xdp_to_ptr`, `tun_ptr_to_xdp`, `tun_get_socket`, `tun_get_tx_ring`.
- Global PHY feature arrays and bitmaps such as `phy_basic_features`, `phy_gbit_features`, `phy_10gbit_features`, and related exported arrays.

Important ABI types visible include `spi_mem`, `spi_mem_op`, `spi_driver`, `spi_board_info`, `spi_replaced_transfers`, `spmi_device`, `spmi_controller`, `spmi_driver`, `mii_if_info`, `ethtool_cmd`, `mii_ioctl_data`, `mii_bus`, `mdio_device`, `mdio_board_info`, `phy_device`, `phy_driver`, `phy_setting`, `fixed_phy_status`, `ptr_ring`, `ppp_channel`, `ppp_channel_ops`, and the start of `compressor`.

Dependencies are represented through referenced kernel headers rather than source includes: `include/linux/spi/spi.h`, `include/linux/spi/spi-mem.h`, `include/linux/spmi.h`, `include/linux/phy.h`, `include/linux/mdio.h`, `include/linux/mii.h`, `include/uapi/linux/ethtool.h`, `include/uapi/linux/mii.h`, `include/linux/phy_fixed.h`, `include/linux/ptr_ring.h`, `include/linux/mm_types.h`, and PPP headers.

Integration role: this file is not implementation code; it is ABI test data consumed by libabigail’s diff/suppression tests. The stable identifiers are the XML type graph and `elf-symbol-id` values. Changes to struct layout, exported functions, enum values, pointer/function signatures, or symbol visibility would affect ABI comparison behavior.

Risks and study notes:

- The chunk starts and ends mid-document, so some type IDs and surrounding XML context are unavailable.
- Type IDs are local to the full ABIXML graph; do not interpret unresolved IDs without the rest of the file.
- Many structs are kernel ABI-sensitive because member offsets and sizes are recorded exactly.
- Bitfield-like members appear with non-byte-aligned offsets, e.g. `mii_if_info` and `phy_device`; these are especially sensitive to compiler/layout changes.
- Anonymous structs/unions are significant despite synthetic names like `__anonymous_struct__`.
- For suppression-test work, focus on whether expected ABI changes are matched or ignored by suppression rules, not on runtime behavior of the kernel subsystems themselves.
