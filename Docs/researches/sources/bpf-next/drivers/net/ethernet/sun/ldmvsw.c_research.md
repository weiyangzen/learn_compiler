# Research: sources/bpf-next/drivers/net/ethernet/sun/ldmvsw.c

Source group: `group-002659-934f8cbb221d`
Grouped report: `Docs/researches/groups/group-002659-934f8cbb221d_research.md`

## `sources/bpf-next/drivers/net/ethernet/sun/ldmvsw.c`
Purpose: this is a Sun4v LDOM virtual switch port driver. It exposes each `vsw-port` as a Linux `net_device`, while delegating most transport/data-path behavior to the shared Sun virtual networking helpers in `sunvnet_common.h`.

Important symbols/configuration:
- Module identity: `DRV_MODULE_NAME`, `DRV_MODULE_VERSION`, `version[]`, module metadata.
- Transport/versioning:
  - `vsw_versions[]` lists supported VIO protocol versions in descending preference.
  - `vsw_ldc_cfg` sets LDC mode to `LDC_MODE_UNRELIABLE` with `mtu = 64` and `sunvnet_event_common` as the event handler.
  - `vsw_vio_ops` wires attribute exchange and handshake completion to common helpers.
- Netdev/ethtool surface:
  - `vsw_ethtool_ops` only exposes driver info, debug `msg_enable`, and link state.
  - `vsw_ops` binds open/stop, RX mode, MAC address setting, TX timeout, TX, queue selection, and optional poll controller.
  - `vsw_select_queue()` returns `port->q_index`, so transmit queue mapping is driven by per-port state from the common layer.
- Device instantiation:
  - `vsw_alloc_netdev()` creates a multiqueue Ethernet device with `VNET_MAX_TXQS`, fixed head/tailroom, checksum/scatter-gather features, and MTU range `ETH_MIN_MTU..VNET_MAX_MTU`.
  - Interface names are formatted as `vif<handle>.<port_id>`.
  - The visible MAC address for these interfaces is the static `vsw_port_hwaddr`; the peer MAC is stored separately in `port->raddr`.
- Shared virtual-switch tracking:
  - Global `vnet_list` plus `vnet_list_mutex` group ports by parent switch.
  - `vsw_get_vnet()` walks the machine description, finds the parent `"virtual-network-switch"`, reads `local-mac-address` and `cfg-handle`, and reuses or allocates one `struct vnet` keyed by `local_mac`.
- Probe/remove:
  - `vsw_port_probe()` reads `remote-mac-address` and `id` from machine description, associates the port with a shared `vnet`, allocates/registers the netdev, initializes VIO/LDC/NAPI/timers, inserts the port onto `vp->port_list`, and brings the port up.
  - `vsw_port_remove()` stops timers/NAPI/netdev, removes the port from RCU lists, frees TX buffers/LDC state, and frees the netdev.
  - Module init/exit register and unregister a `vio_driver` matching `.type = "vsw-port"`.

Dependencies/integration role:
- Direct dependencies are Linux networking core, ethtool, timer/NAPI infrastructure, Sun machine-description (`mdesc_*`) APIs, VIO/LDC (`asm/vio.h`, `asm/ldc.h`), and the local shared implementation surface in `sunvnet_common.h`.
- This file is a thin adapter between the VIO subsystem and the shared sunvnet transport logic. It contributes ldmvsw-specific discovery, naming, per-port `net_device` setup, and lifetime management; TX/RX mechanics are intentionally centralized in the common helpers.

Risks:
- `vsw_get_vnet()` groups `struct vnet` objects solely by `local_mac`; if distinct switches could share that value, ports would be coalesced into one shared object.
- Lifetime is split across a global list, RCU port lists, and separate driver unregister/cleanup phases; correctness depends on `vio_unregister_driver()` removing ports before `vsw_cleanup()`.
- The interface MAC is intentionally synthetic (`FE:FF:FF:FF:FF:FF`), while the remote endpoint MAC is kept in `port->raddr`; anyone reading the device address must understand that distinction.
- `sprintf(dev->name, ...)` writes directly into `dev->name`; the resulting format is short here, but it is still a fixed-buffer naming path.
- TSO is forcibly disabled (`port->tso = false`) because the comment says it misbehaves in bridge mode; performance tuning must respect that design choice.

Study notes:
- Start with `vsw_port_probe()`; it shows the full integration path from firmware description to registered `net_device`.
- The file is intentionally small because most behavior is outsourced to `sunvnet_*_common`; the key local logic is topology discovery and object lifetime.
- Pay attention to the distinction between `struct vnet` (shared switch-level object) and `struct vnet_port` (per-netdev/per-port object).
