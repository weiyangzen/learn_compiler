# Research: sources/bpf-next/include/linux/wwan.h

Source group: `group-003824-6ed8a4e44876`
Grouped report: `Docs/researches/groups/group-003824-6ed8a4e44876_research.md`

## `sources/bpf-next/include/linux/wwan.h`
- Purpose: public WWAN core API for modem-style character ports and WWAN network link registration.
- Important symbols: `enum wwan_port_type` enumerates exposed user-facing port roles; `struct wwan_port_ops` defines low-level `start`, `stop`, `tx`, and optional blocking/poll TX hooks; `struct wwan_port_caps` describes fragment/headroom constraints; `struct wwan_ops` defines network-device creation/removal hooks.
- Port integration: `wwan_create_port()`/`wwan_remove_port()` register a port against a shared parent device; `wwan_port_rx()` feeds incoming data to the core; `wwan_port_txoff()`/`wwan_port_txon()` implement flow-control signaling; `wwan_port_get_drvdata()` returns driver-private state.
- Netdev integration: `struct wwan_netdev_priv` reserves `link_id` plus tail-allocated driver storage; `wwan_netdev_drvpriv()` extracts that storage from `netdev_priv()`. `WWAN_NO_DEFAULT_LINK` disables automatic default link creation.
- Dependencies: ties together `device`, `net_device`, `sk_buff`, `poll`, and rtnetlink/newlink concepts via `netlink_ext_ack` and `list_head`.
- Configuration: `CONFIG_WWAN_DEBUGFS` gates debugfs helpers; otherwise the stubs return `ERR_PTR(-ENODEV)` / no-op.
- Risks: API ownership/lifetime are important but not enforced here. `tx` is explicitly non-blocking while `tx_blocking` is optional, so callers/drivers must not conflate those paths. `caps` is passed as mutable `struct wwan_port_caps *`, so callers should check whether implementations retain or copy it in the source.
- Study notes: this header is mostly a contract boundary. To understand behavior, pair it with WWAN core implementation and a concrete port driver.
