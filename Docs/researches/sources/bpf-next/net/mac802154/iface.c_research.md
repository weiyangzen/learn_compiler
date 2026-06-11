# Research: sources/bpf-next/net/mac802154/iface.c

Source group: `group-004098-ad649fb99c1d`
Grouped report: `Docs/researches/groups/group-004098-ad649fb99c1d_research.md`

## `sources/bpf-next/net/mac802154/iface.c`
- Purpose: network-interface lifecycle and dataplane glue for mac802154, including netdev setup, address/header operations, open/close policy, MAC parameter consistency checks, and interface registration/removal.
- Important symbols: `mac802154_wpan_update_llsec()` syncs PAN/address state into LLSEC; ioctl/MAC address handlers `mac802154_wpan_ioctl()` and `mac802154_wpan_mac_addr()`; `ieee802154_setup_hw()` programs hardware defaults from `wpan_dev`; open/close paths `mac802154_wpan_open()` / `mac802154_slave_close()`; concurrency checker `ieee802154_check_concurrent_iface()`; header builders `ieee802154_header_create()` and `mac802154_header_create()` plus parse helper; netdev ops tables for WPAN vs monitor; `ieee802154_if_add()` / `ieee802154_if_remove()` / `ieee802154_remove_interfaces()`; netdev rename notifier.
- Dependencies: netdevice core, cfg802154/wpan APIs, `ieee802154_i.h`, `driver-ops.h`, LLSEC helpers, 802.15.4 header encode/decode helpers.
- Integration role: this is where logical WPAN interfaces become Linux netdevices and where per-interface software state is reconciled with shared-PHY hardware constraints. It also forms outgoing MAC headers for socket-originated traffic.
- Risks: shared-PHY concurrency policy is strict: multiple active non-monitor interfaces are rejected, and hardware-backed MAC settings must match across active interfaces. Header creation mixes LLSEC policy, address-mode selection, and payload-length validation, so malformed control blocks or address settings can fail transmission early.
- Study notes: follow the lifecycle in order: `ieee802154_if_add()` -> `ieee802154_setup_sdata()` -> `mac802154_wpan_open()` -> `ieee802154_setup_hw()`/`drv_start()`. The two header-create functions serve different call sites: WPAN-specific header ops versus generic `hard_header` for datagram sockets.
