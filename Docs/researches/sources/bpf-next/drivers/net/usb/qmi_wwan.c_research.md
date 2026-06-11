# Research: sources/bpf-next/drivers/net/usb/qmi_wwan.c

Source group: `group-002710-4f5a24b018b9`
Grouped report: `Docs/researches/groups/group-002710-4f5a24b018b9_research.md`

## `sources/bpf-next/drivers/net/usb/qmi_wwan.c`

Purpose: Linux USB `usbnet`-based WWAN driver for Qualcomm MSM Interface devices. It binds USB modem interfaces, exposes packet I/O as a network device, and registers the QMI management channel through the `cdc-wdm` subdriver so userspace modem managers can speak QMI separately from data traffic.

Important symbols/configuration:
- `struct qmi_wwan_state`: per-device private state stored in `usbnet->data`; tracks `control`/`data` interfaces, `subdriver`, PM refcount, and mode flags.
- Flags:
  - `QMI_WWAN_FLAG_RAWIP`: switch netdev between Ethernet framing and raw IP framing.
  - `QMI_WWAN_FLAG_MUX`: enable QMAP/QMIMUX demux path.
  - `QMI_WWAN_FLAG_PASS_THROUGH`: mark RX packets as `ETH_P_MAP` without normal fixup.
- `qmi_wwan_netdev_setup()`: reconfigures the netdev type/headers for raw IP vs Ethernet and updates MTU/buffer sizing.
- Sysfs under `qmi/`: `raw_ip`, `add_mux`, `del_mux`, `pass_through`; per-mux netdevs also expose `qmap/mux_id`.
- `qmimux_*`: creates stacked virtual netdevices (`qmimux%d`) and prepends/parses `struct qmimux_hdr` for QMAP-style multiplexed channels.
- `qmi_wwan_rx_fixup()`: central RX framing repair/demux path. Handles muxed packets, pass-through mode, raw-IP detection, Ethernet header synthesis, and buggy firmware destination MAC repair.
- `qmi_wwan_manage_power()` and `qmi_wwan_cdc_wdm_manage_power()`: merge autosuspend state between `usbnet` and the `cdc-wdm` subdriver.
- `qmi_wwan_bind()` / `qmi_wwan_unbind()`: parse CDC descriptors, claim secondary interface if needed, register `cdc-wdm`, apply DTR quirk, sanitize MAC address, attach sysfs/netdev ops.
- `products[]`: very large USB ID table plus helper macros `QMI_FIXED_INTF`, `QMI_QUIRK_SET_DTR`, `QMI_MATCH_FF_FF_FF`; `driver_info->data` carries the DTR quirk bit.

Dependencies:
- Kernel USB/network stack: `usbnet`, `cdc-wdm`, CDC descriptor parsing, rtnetlink, netdevice upper/lower stacking, sysfs attributes.
- RX/TX behavior depends on Linux sk_buff helpers and protocol constants like `ETH_P_IP`, `ETH_P_IPV6`, `ETH_P_MAP`.
- Power management integrates with USB autosuspend and remote wakeup.
- Userspace integration is implicit via exposed network interface(s) and `cdc-wdm` character device for QMI control.

Integration role:
- Serves as the glue between USB composite modem interfaces and the kernel networking stack.
- `probe` filters unsuitable interfaces, handles dynamic IDs, vendor-specific interface-number quirks, and rejects likely DIAG interfaces (`bNumEndpoints == 2`).
- `bind` may split control/data across interfaces via CDC Union descriptors, then hands control-plane traffic to `cdc-wdm` while keeping data-plane traffic in `usbnet`.
- `disconnect` additionally tears down any mux child netdevices before delegating to `usbnet_disconnect()`.

Risks / sharp edges:
- Mode changes (`raw_ip`) are blocked while the netdev is running and require notifier approval; other subsystems can veto type changes.
- `pass_through` can only be enabled on raw-IP devices, and raw-IP cannot be cleared while pass-through is active.
- RX heuristics are intentionally simple: protocol detection is based on first nibble, and malformed mux lengths or unknown protocols are dropped.
- QMIMUX child lookup depends on upper-device relationships and RCU traversal; teardown paths must coordinate with RTNL.
- DTR behavior is device-specific; this file uses both explicit ID quirks and a broad USB-version heuristic (`bcdUSB >= 0x0201`) for wake/state preservation.
- Dynamic-ID support overwrites missing `driver_info`, explicitly disabling normal usbnet blacklisting for those entries.

Study notes:
- Read this as three layers: USB interface binding (`probe`/`bind`), netdev mode management (`raw_ip` vs Ethernet), and optional QMAP multiplexing (`qmimux_*`).
- The RX fixup functions are the core behavioral logic; they show how firmware quirks are normalized before packets reach the stack.
- The device table is not just inventory: matching style encodes assumptions about interface layout, dynamic numbering, and which devices require DTR handling.
