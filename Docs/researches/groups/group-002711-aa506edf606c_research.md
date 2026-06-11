## `sources/bpf-next/drivers/net/usb/r8152.c`

Purpose: the full vendor-mode USB Ethernet driver for Realtek RTL8152/RTL8153/RTL8156/RTL8157 families. It owns low-level register I/O, PHY/firmware bring-up, Rx/Tx aggregation, NAPI/URB data paths, ethtool/MII control, WoL, and runtime/system power management.

Important symbols/configuration:
- Hardware ABI is encoded in the large `PLA_*`, `USB_*`, `OCP_*`, and `SRAM_*` register/bitfield macros. These are the critical chip-facing contract.
- `struct r8152` is the core per-device state: USB pipes, `net_device`, URBs, workqueues, tasklet, MII state, firmware state, descriptor ops, and per-chip `rtl_ops`.
- Per-generation behavior is selected through `enum rtl_version` plus `rtl_ops_init()`, which binds version-specific `init/enable/disable/up/down/hw_phy_cfg/autosuspend/change_mtu` callbacks.
- Descriptor ABI differs by chip generation: `rx_desc`/`tx_desc` versus `rx_desc_v2`/`tx_desc_v2`, wired in `r8152_desc_init()` and `r8157_desc_init()`.
- Firmware file format is explicitly modeled with packed structs (`fw_header`, `fw_block`, `fw_mac`, `fw_phy_*`) and validated by `rtl8152_check_firmware()` plus checksum verification via SHA-256 in `rtl8152_fw_verify_checksum()`.
- Module firmware selection is version-dependent in `rtl_fw_init()` via `FIRMWARE_8153A_*`, `FIRMWARE_8153B_2`, `FIRMWARE_8153C_1`, `FIRMWARE_8156A_2`, and `FIRMWARE_8156B_2`.

Dependencies:
- Linux USB core (`usb_control_msg`, URBs, reset/suspend hooks), networking core (`net_device`, NAPI, GRO, skb helpers), PHY/MII/ethtool APIs, ACPI for MAC pass-through, firmware loader, and crypto SHA-256.
- Exports `rtl8152_get_version()` for other drivers to detect whether vendor mode is available.

Integration role:
- Registers two USB-side entry points: `rtl8152_cfgselector_driver` chooses the vendor-specific configuration, then `rtl8152_driver` handles normal probe/disconnect/suspend/reset.
- `rtl8152_probe_once()` allocates/registers the NIC, configures feature flags, sets up MII and ethtool ops, queues PHY firmware work, and installs version-specific behavior.
- The normal runtime flow is `probe -> rtl_ops.init -> hw_phy_work -> open -> rtl_ops.up -> link-driven rtl_ops.enable/disable`.
- MAC address sourcing integrates platform MAC, ACPI pass-through (`vendor_mac_passthru_addr_read()`), or device backup registers.

Risks:
- Error handling is defensive but complex: failed control transfers mark the device `RTL8152_INACCESSIBLE`, suppress further register access, and may queue USB reset. This protects hardware state but creates many state-machine edges.
- Concurrency is nontrivial across URB callbacks, NAPI, tasklet, delayed work, PM callbacks, and USB reset hooks. `WORK_ENABLE`, `SELECTIVE_SUSPEND`, `RTL8152_LINK_CHG`, and `IN_PRE_RESET` are key coordination bits.
- Version-specific magic values are extensive, especially in PHY config and firmware apply paths; regressions are likely if a new chip revision reuses a path with slightly different register semantics.
- Firmware parsing is strict and order-sensitive; malformed or mismatched firmware blocks are rejected, but applying the wrong “valid” firmware for a version would still be high risk.

Study notes:
- Best entry points for reading are `rtl_ops_init()`, `rtl_fw_init()`, `rtl8152_probe_once()`, `set_carrier()`, and `rtl8152_set_speed()`.
- Data path: `rtl8152_start_xmit() -> tx_bottom() -> r8152_tx_agg_fill()` and `read_bulk_callback() -> rx_bottom()`.
- Control path: `r8152_control_msg()` is the root of most register access, then `generic_ocp_read/write()`, `ocp_reg_*()`, and MDIO helpers.
- Firmware path: `rtl8152_request_firmware() -> rtl8152_check_firmware() -> rtl8152_apply_firmware()`.

## `sources/bpf-next/drivers/net/usb/r8153_ecm.c`

Purpose: a much smaller CDC-ECM-mode driver for RTL8153-class devices that present a standard USB CDC Ethernet interface instead of using the full vendor driver.

Important symbols/configuration:
- `pla_read_word()` and `pla_write_word()` implement vendor control-register access on top of `usbnet_read_cmd()`/`usbnet_write_cmd()`, including partial-word byte-enable handling.
- `r8153_ecm_mdio_read()` and `r8153_ecm_mdio_write()` switch the OCP window via `OCP_BASE` (`0xe86c`) and then access PHY registers at `0xb400 + reg * 2`.
- `r8153_bind()` layers MII callbacks onto the generic `usbnet_cdc_bind()` result.
- `r8153_info` declares the usbnet behavior, and `products[]` limits binding to CDC Ethernet-class Realtek/Lenovo IDs.

Dependencies:
- Relies on the generic `usbnet` CDC support (`usbnet_cdc_bind`, `usbnet_cdc_status`, `usbnet_manage_power`) rather than implementing its own URB/NAPI/ethtool stack.
- Uses shared Realtek request constants from `<linux/usb/r8152.h>`.

Integration role:
- Serves as the fallback/alternate driver when the device is operating in CDC ECM mode.
- `rtl8153_ecm_probe()` explicitly defers to the vendor driver when `CONFIG_USB_RTL8152` is reachable and `rtl8152_get_version(intf)` recognizes vendor-mode hardware; only unknown/non-vendor cases proceed to `usbnet_probe()`.

Risks:
- MDIO access still depends on Realtek-specific vendor commands even though the transport is generic ECM.
- `pla_write_word()` is a read-modify-write control transfer sequence, so failures in either half can leave registers unchanged or stale; the file adds no extra recovery layer like `r8152.c` does.
- Feature surface is intentionally narrow: no vendor firmware loading, PHY tuning tables, advanced PM policy, WoL setup, or custom stats path.

Study notes:
- This file is best read as a compatibility shim, not a peer to `r8152.c`.
- The key design point is coexistence: if vendor mode is supported, this driver opts out; otherwise it reuses the `usbnet` framework with just enough Realtek register access to expose MII/PHY operations.
