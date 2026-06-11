## `sources/bpf-next/drivers/net/tun.c`
- Purpose: full TUN/TAP character-device and netdevice driver, bridging userspace file/socket I/O with kernel networking. Core state lives in `struct tun_file` (per-open queue/socket/NAPI/XDP RXQ) and `struct tun_struct` (per-device queues, filters, flow steering, XDP/BPF programs, ethtool state, ownership/persistence).
- Important symbols/configuration: queue selection and flow cache (`tun_flow_*`, `tun_select_queue`, `MAX_TAP_QUEUES`, `MAX_TAP_FLOWS`); ingress/egress data paths (`tun_get_user`, `tun_do_read`, `tun_net_xmit`, `tun_xdp_xmit`, `tun_xdp_one`); lifecycle/control (`tun_attach`, `__tun_detach`, `tun_set_iff`, `__tun_chr_ioctl`); feature flags (`IFF_*`, `TUN_FEATURES`, `TUN_USER_FEATURES`), NAPI/XDP/BPF hooks, TAP MAC filter (`tap_filter`).
- Dependencies/integration/risk/study notes: depends heavily on net/core, `usb?` no, `virtio_net_hdr` helpers from [tun_vnet.h](/home/sansha/Github/learn_compiler/sources/bpf-next/drivers/net/tun_vnet.h), BPF/XDP, RCU, rtnl, ptr_ring, ethtool, miscdevice, and netlink link ops. Integration role is both `/dev/net/tun` ABI and `rtnl_link_ops` provider. Main risks are concurrency/refcount mistakes across RCU+rtnl+socket refs, queue detach/reattach edge cases, and subtle split data paths for skb vs XDP vs NAPI-frags; best study path is `tun_chr_open` → `TUNSETIFF`/`tun_set_iff` → `tun_attach` → `tun_get_user`/`tun_do_read`.

## `sources/bpf-next/drivers/net/tun_vnet.h`
- Purpose: inline helper layer for the TUN virtio-net header ABI, especially endianness handling, ioctl helpers, header sizing, and skb/header translation.
- Important symbols/configuration: endianness flags `TUN_VNET_LE`/`TUN_VNET_BE`; ioctl dispatcher `tun_vnet_ioctl`; conversion helpers `tun_vnet16_to_cpu`/`cpu_to_tun_vnet16`; header marshal/unmarshal helpers `__tun_vnet_hdr_get`, `__tun_vnet_hdr_put`, `tun_vnet_hdr_tnl_to_skb`, `tun_vnet_hdr_tnl_from_skb`; guest-feature inference via `tun_vnet_hdr_guest_features`.
- Dependencies/integration/risk/study notes: tightly coupled to `tun.c` ingress/egress and to virtio-net header helpers. Cross-endian support is gated by `CONFIG_TUN_VNET_CROSS_LE`. Risk is ABI breakage from header-size/endianness mismatches and feature inference by size rather than negotiated capability; study the `TUNSETVNET*` ioctls together with `tun_get_user`/`tun_put_user`.

## `sources/bpf-next/drivers/net/usb/Kconfig`
- Purpose: Kconfig menu for USB networking drivers, defining the umbrella `USB_NET_DRIVERS` menu and per-driver tristate/bool options plus dependency and symbol selection rules.
- Important symbols/configuration: framework switch `USB_USBNET`; direct driver symbols like `USB_NET_AX8817X`, `USB_NET_AQC111`, `USB_RTL8152`, `USB_LAN78XX`; dependency propagation through `depends on`, `select`, `imply`, and defaults.
- Dependencies/integration/risk/study notes: this file controls which source objects in `drivers/net/usb/Makefile` build, and which subsystem symbols are pulled in (`MII`, `PHYLIB`, `PHYLINK`, `CRC32`, `USB_WDM`, etc.). Risk is mostly config combinatorics and unexpected symbol enablement; study it alongside the Makefile to map config symbols to produced modules.

## `sources/bpf-next/drivers/net/usb/Makefile`
- Purpose: build mapping from Kconfig symbols to USB net driver objects/modules.
- Important symbols/configuration: single-object mappings like `obj-$(CONFIG_USB_NET_AQC111) += aqc111.o`; multi-object aggregation for ASIX via `asix-y := asix_devices.o asix_common.o ax88172a.o`.
- Dependencies/integration/risk/study notes: integration is straightforward Kbuild wiring, but the ASIX entry is important because `asix.o` is a composite of three implementation files rather than a single translation unit. Study this first when tracing symbol ownership across the ASIX code.

## `sources/bpf-next/drivers/net/usb/aqc111.c`
- Purpose: usbnet-based driver for Aquantia/ASIX 5G/2.5G USB Ethernet adapters, handling control-register I/O, link setup, checksum/VLAN features, WOL, suspend/resume, and custom RX/TX framing.
- Important symbols/configuration: USB vendor command wrappers (`aqc111_read*_cmd*`, `aqc111_write*_cmd*`); per-device private state `struct aqc111_data`; ethtool hooks for firmware/WOL/link settings; datapath framing via `aqc111_rx_fixup` and `aqc111_tx_fixup`; lifecycle hooks `aqc111_bind`, `aqc111_reset`, `aqc111_link_reset`, `aqc111_suspend`, `aqc111_resume`.
- Dependencies/integration/risk/study notes: depends on usbnet core, register/bit definitions from [aqc111.h](/home/sansha/Github/learn_compiler/sources/bpf-next/drivers/net/usb/aqc111.h), ethtool, VLAN, CDC IDs, and USB PM. Integration role is a `usb_driver` exposing several `driver_info` variants and device IDs. Risks are register-sequencing sensitivity, many unchecked vendor-command return values in setup paths, packet descriptor parsing in `aqc111_rx_fixup`, and PM/WOL state restoration; study `aqc111_bind` + `aqc111_reset` + `aqc111_link_reset` before RX/TX fixups.

## `sources/bpf-next/drivers/net/usb/aqc111.h`
- Purpose: hardware ABI header for the AQC111 family, defining vendor commands, SFR register offsets/bitfields, PHY operation bits, packet descriptor layouts, feature masks, and the private driver state struct.
- Important symbols/configuration: feature masks `AQ_SUPPORT_FEATURE`, `AQ_SUPPORT_HW_FEATURE`, `AQ_SUPPORT_VLAN_FEATURE`; device state `struct aqc111_data`; WOL payload `struct aqc111_wol_cfg`; RX/TX descriptor bitfields such as `AQ_TX_DESC_*`, `AQ_RX_PD_*`, `AQ_RX_DH_*`; static bulk-in profiles `AQC111_BULKIN_SIZE`.
- Dependencies/integration/risk/study notes: consumed almost entirely by `aqc111.c`, with the arrays/bitfields encoding the device protocol and framing ABI. Risk is low-level misprogramming from magic values and packed-layout assumptions; study this header in parallel with the corresponding register writes in reset/link/suspend code.

## `sources/bpf-next/drivers/net/usb/asix.h`
- Purpose: shared definitions and prototypes for the ASIX AX8817x/AX88772/AX88178 family driver set.
- Important symbols/configuration: command/register constants (`AX_CMD_*`, `AX_MEDIUM_*`, `AX_RX_CTL_*`, GPIO bits); small shared state containers `struct asix_data`, `struct asix_rx_fixup_info`, `struct asix_common_private`; exported helper APIs for USB commands, MDIO, multicast, EEPROM, MAC address, RX/TX fixups.
- Dependencies/integration/risk/study notes: this is the contract between [asix_common.c](/home/sansha/Github/learn_compiler/sources/bpf-next/drivers/net/usb/asix_common.c), [asix_devices.c](/home/sansha/Github/learn_compiler/sources/bpf-next/drivers/net/usb/asix_devices.c), and [ax88172a.c](/home/sansha/Github/learn_compiler/sources/bpf-next/drivers/net/usb/ax88172a.c), plus usbnet/phylib/phylink. Risk centers on reused scratch storage in `dev->data` and shared state layouts that multiple device variants depend on.

## `sources/bpf-next/drivers/net/usb/asix_common.c`
- Purpose: common ASIX support code for vendor command transport, multicast programming, MDIO access, EEPROM/MAC/WOL operations, and generic ASIX multi-packet RX/TX framing helpers.
- Important symbols/configuration: command wrappers `asix_read_cmd`/`asix_write_cmd`; MII mode switching and host-enable polling (`asix_set_sw_mii`, `asix_set_hw_mii`, `asix_check_host_enable`); framing functions `asix_rx_fixup_internal` and `asix_tx_fixup`; shared admin helpers for PHY, RX_CTL, medium status, EEPROM, MAC, and WOL.
- Dependencies/integration/risk/study notes: central utility layer for both `asix_devices.c` and `ax88172a.c`, built on usbnet, phylib MDIO, and ASIX framing rules. Biggest risk is stream reassembly correctness in `asix_rx_fixup_internal` across split URBs and silent desync recovery; study that function carefully if debugging corruption or drop behavior.

## `sources/bpf-next/drivers/net/usb/asix_devices.c`
- Purpose: main ASIX device-family implementation for AX88172/772/772A/772B/88178 and related rebrands, including bind/reset/link logic, phylink integration for newer variants, and USB device ID tables.
- Important symbols/configuration: legacy MII-based paths (`ax88172_bind`, `ax88172_link_reset`, `ax88178_reset`, `ax88178_change_mtu`); phylink-based AX88772 path (`ax88772_bind`, `ax88772_init_mdio`, `ax88772_phylink_setup`, `ax88772_init_phy`, suspend/resume/reset helpers); `driver_info` tables and `products[]`.
- Dependencies/integration/risk/study notes: integrates ASIX common helpers, usbnet callbacks, phylib/phylink, runtime PM, and device-specific PHY/GPIO/EEPROM quirks. Risks are variant-specific reset sequences, mixed legacy-MII and phylink codepaths in one file, and PM interactions explicitly called out in comments; study per-family `driver_info` entries to see which lifecycle hooks each product actually uses.

## `sources/bpf-next/drivers/net/usb/ax88172a.c`
- Purpose: dedicated AX88172A implementation built on usbnet plus phylib, for devices with selectable internal/external PHY and ASIX multi-packet framing.
- Important symbols/configuration: private state `struct ax88172a_private`; MDIO setup/removal (`ax88172a_init_mdio`, `ax88172a_remove_mdio`); PHY selection/reset and connection (`ax88172a_bind`, `ax88172a_reset_phy`, `ax88172a_reset`, `ax88172a_adjust_link`); RX path reuse via `ax88172a_rx_fixup` wrapping `asix_rx_fixup_internal`.
- Dependencies/integration/risk/study notes: depends on shared ASIX helpers from `asix_common.c`, phylib rather than phylink, and exports `ax88172a_info` consumed by the ASIX composite driver. Risks are PHY-mode detection/reset ordering and repeated PHY connect/start in reset flow; study `ax88172a_bind` → `ax88172a_reset` → `ax88172a_adjust_link` as the main control path.
