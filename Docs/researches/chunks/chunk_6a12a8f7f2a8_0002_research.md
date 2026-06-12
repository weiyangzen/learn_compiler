# Chunk Research: chunk_6a12a8f7f2a8_0002

Source path: `sources/linux/drivers/net/ethernet/intel/ice/ice_main.c`
Line range: 9671-9821

## Scope

This chunk covers the PF netdev stop path, the transmit offload feature validator, and the two `net_device_ops` tables used by the Intel `ice` Ethernet driver:

- `ice_stop()` closes a running netdev/VSI and optionally drives the physical link down.
- `ice_features_check()` rejects checksum/GSO offloads for SKBs whose header geometry cannot fit the device transmit descriptor limits.
- `ice_netdev_safe_mode_ops` exposes a reduced netdev operation set for safe mode.
- `ice_netdev_ops` exposes the normal operation set for PF netdevs, including SR-IOV, VLAN, TC, bridge/FDB, XDP, AF_XDP, and timestamp callbacks.

The chunk begins after `ice_open_internal()` and ends at the close of the normal `net_device_ops` initializer. It does not include the preceding open path or the later code that installs these operation tables onto a `struct net_device`.

## APIs And Entry Points

### `ice_stop(struct net_device *netdev)`

`ice_stop()` is an exported driver function in this file and is declared in `ice.h`; it is wired into both PF safe-mode and normal `net_device_ops` tables in this chunk and is also reused by the subfunction Ethernet netdev ops in `ice_sf_eth.c`.

Visible API behavior:

- Inputs: Linux networking core supplies the `struct net_device *`.
- Local object lookup: `netdev_priv(netdev)` returns `struct ice_netdev_priv`, then `np->vsi` and `vsi->back` provide the active VSI and PF.
- Reset guard: if `ice_is_reset_in_progress(pf->state)` is true, the function logs a netdev error and returns `-EBUSY`.
- Optional PHY shutdown: if `ICE_FLAG_LINK_DOWN_ON_CLOSE_ENA` is set in `pf->flags`, `ice_phy_cfg(vsi, false)` is called to disable link.
- Close operation: `ice_vsi_close(vsi)` is called on the normal path and also on PHY configuration failure after logging.
- Return values: `0` on normal close, `-EBUSY` during reset, and `-EIO` when the optional link-down reconfiguration fails.

The comment says "Returns success only - not allowed to fail", but the implementation returns errors for reset-in-progress and PHY link-down failures.

### `ice_features_check(struct sk_buff *skb, struct net_device *netdev, netdev_features_t features)`

This static callback is assigned to `.ndo_features_check` only in `ice_netdev_ops`, not in the safe-mode ops table. It validates packet layout against hardware transmit descriptor field limits before the stack relies on checksum or GSO offload.

Visible API behavior:

- If `skb->ip_summed != CHECKSUM_PARTIAL`, no checksum or GSO offload work is needed, so the input `features` mask is returned unchanged.
- If the SKB is GSO and `gso_size` is below `ICE_TXD_CTX_MIN_MSS` (64 bytes), the GSO feature bits are cleared from the local `features` mask.
- The outer MAC/network offset from `skb_network_offset()` must fit `ICE_TXD_MACLEN_MAX` and be even.
- The outer network header length from `skb_network_header_len()` must fit `ICE_TXD_IPLEN_MAX` and be even.
- For encapsulated packets, the inner network header length must fit `ICE_TXD_IPLEN_MAX` and be even.
- For encapsulated GSO packets of GRE or UDP tunnel type, the outer L4/tunnel header span from `skb_transport_header()` to `skb_inner_network_header()` must fit `ICE_TXD_L4LEN_MAX` and be even.
- Any geometry failure jumps to `out_rm_features` and returns `features & ~(NETIF_F_CSUM_MASK | NETIF_F_GSO_MASK)`.

The callback ignores the `netdev` argument with `__always_unused`; all decisions in this chunk are based on the SKB and static descriptor constants.

### `ice_netdev_safe_mode_ops`

This static `const struct net_device_ops` table provides the reduced operation surface used when `ice_is_safe_mode(pf)` selects safe mode during netdev setup.

Assigned callbacks:

- Lifecycle and TX: `.ndo_open = ice_open`, `.ndo_stop = ice_stop`, `.ndo_start_xmit = ice_start_xmit`.
- Basic configuration/stats: `.ndo_set_mac_address`, `.ndo_validate_addr = eth_validate_addr`, `.ndo_change_mtu`, `.ndo_get_stats64`, `.ndo_tx_timeout`.
- XDP: `.ndo_bpf = ice_xdp_safe_mode`.

Notably absent from safe mode are queue selection, feature validation/fix/set callbacks, VLAN ops, SR-IOV VF controls, TC offload, bridge/FDB hooks, XDP transmit, AF_XDP wakeup, and hardware timestamp callbacks.

### `ice_netdev_ops`

This static `const struct net_device_ops` table is the normal PF netdev operation surface. It includes:

- Core lifecycle/TX: `.ndo_open`, `.ndo_stop`, `.ndo_start_xmit`, `.ndo_select_queue`, `.ndo_tx_timeout`.
- Offload feature handling: `.ndo_features_check = ice_features_check`, `.ndo_fix_features = ice_fix_features`, `.ndo_set_features = ice_set_features`.
- Addressing and MTU: `.ndo_set_rx_mode`, `.ndo_set_mac_address`, `.ndo_validate_addr`, `.ndo_change_mtu`, `.ndo_get_stats64`, `.ndo_set_tx_maxrate`.
- SR-IOV VF controls: spoof check, MAC, config, trust, port VLAN, link state, stats, and bandwidth.
- VLAN: `.ndo_vlan_rx_add_vid`, `.ndo_vlan_rx_kill_vid`.
- TC and switchdev-style hooks: `.ndo_setup_tc`, `.ndo_bridge_getlink`, `.ndo_bridge_setlink`, `.ndo_fdb_add`, `.ndo_fdb_del`.
- Optional RFS: `.ndo_rx_flow_steer = ice_rx_flow_steer` under `CONFIG_RFS_ACCEL`.
- XDP/AF_XDP: `.ndo_bpf = ice_xdp`, `.ndo_xdp_xmit = ice_xdp_xmit`, `.ndo_xsk_wakeup = ice_xsk_wakeup`.
- PTP timestamping: `.ndo_hwtstamp_get = ice_ptp_hwtstamp_get`, `.ndo_hwtstamp_set = ice_ptp_hwtstamp_set`.

## Control Flow

`ice_stop()` control flow:

1. Resolve private driver state from `netdev` to `np`, `vsi`, and `pf`.
2. If reset is in progress, log `"can't stop net device while reset is in progress"` and return `-EBUSY`; no close helper runs in this branch.
3. If the link-down-on-close private flag is enabled, call `ice_phy_cfg(vsi, false)`.
4. On `ice_phy_cfg()` failure, log either an informational no-media message for `-ENOMEDIUM` or an error for other failures, close the VSI, and return `-EIO`.
5. On success or when link-down-on-close is disabled, close the VSI and return `0`.

`ice_features_check()` control flow:

1. Cache `skb_is_gso(skb)` in `gso`.
2. Return immediately if the SKB is not using partial checksum offload.
3. Potentially clear only GSO bits when GSO MSS is below the ICE minimum.
4. Validate outer MAC length and outer IP header length.
5. If encapsulated, optionally validate the GRE/UDP-tunnel L4 span for GSO packets and always validate inner IP header length.
6. Return the possibly reduced feature mask if all checks pass.
7. On any length/alignment failure, clear both checksum and GSO feature masks from the current feature set.

The operation tables have no runtime branches themselves, but they shape networking-core dispatch: normal netdevs get the full callback set and safe-mode netdevs get the reduced table.

## State And Data Effects

`ice_stop()` mutates driver/device state indirectly:

- Reads `pf->state` through `ice_is_reset_in_progress()`.
- Reads `pf->flags` for `ICE_FLAG_LINK_DOWN_ON_CLOSE_ENA`.
- May call `ice_phy_cfg(vsi, false)`, which depends on `vsi->port_info`, PHY link/media state, current user PHY config, and admin queue PHY programming outside this chunk.
- Always closes the VSI except in the reset-in-progress early return. `ice_vsi_close()` sets `ICE_VSI_DOWN` if not already set, calls `ice_down(vsi)`, clears NAPI queue state, frees IRQs, and frees TX/RX rings.
- Emits netdev log messages for reset and PHY shutdown failures.

`ice_features_check()` does not mutate driver state. It only returns a modified `netdev_features_t` mask for the current SKB. It reads SKB metadata/header pointers and clears software-visible offload feature bits when the packet cannot be safely described to hardware.

The two operation tables are immutable static data. Their state effect is by registration: setup code outside this chunk stores one of these table addresses in `netdev->netdev_ops`, making these callbacks externally reachable through the Linux networking stack.

## Dependencies

Local and driver dependencies visible from this chunk:

- `struct ice_netdev_priv`, `struct ice_vsi`, `struct ice_pf`, `netdev_priv()`, and `ice_netdev_to_pf()`-style ownership conventions outside the chunk.
- Reset state helper `ice_is_reset_in_progress()`.
- PF private flag `ICE_FLAG_LINK_DOWN_ON_CLOSE_ENA`, initialized by default earlier in `ice_main.c` and exposed through the ethtool private flag `"link-down-on-close"`.
- PHY helper `ice_phy_cfg()`, defined earlier in `ice_main.c`; it returns `-ENOMEDIUM` when media is unavailable and may fail on topology/capability/admin-queue errors.
- VSI shutdown helper `ice_vsi_close()` from `ice_lib.c`.
- TX descriptor limits from `ice_lan_tx_rx.h`: `ICE_TXD_MACLEN_MAX`, `ICE_TXD_IPLEN_MAX`, `ICE_TXD_L4LEN_MAX`, and `ICE_TXD_CTX_MIN_MSS`.
- Linux SKB/offload APIs and constants: `skb_is_gso()`, `skb_shinfo()`, `CHECKSUM_PARTIAL`, `NETIF_F_GSO_MASK`, `NETIF_F_CSUM_MASK`, `skb_network_offset()`, `skb_network_header_len()`, `skb_inner_network_header()`, `skb_transport_header()`, `skb_inner_network_header_len()`, `SKB_GSO_GRE`, and `SKB_GSO_UDP_TUNNEL`.
- Normal and safe-mode callback targets defined elsewhere in this file or sibling modules, including `ice_open`, `ice_start_xmit`, `ice_set_mac_address`, `ice_change_mtu`, `ice_get_stats64`, `ice_tx_timeout`, `ice_xdp_safe_mode`, `ice_select_queue`, `ice_fix_features`, `ice_set_rx_mode`, VF management callbacks, VLAN callbacks, TC/bridge/FDB callbacks, XDP callbacks, AF_XDP wakeup, and PTP timestamp callbacks.
- `CONFIG_RFS_ACCEL` controls whether `.ndo_rx_flow_steer` is compiled into the normal ops table.

## Risks And Invariants

- The reset early return in `ice_stop()` means close resources are not released when reset is already in progress. This may be intentional reset serialization, but callers must tolerate `ndo_stop` returning `-EBUSY` despite the function comment claiming stop is not allowed to fail.
- When link-down-on-close is enabled, any `ice_phy_cfg()` error is normalized to `-EIO` after `ice_vsi_close()`. The original error is only preserved in logs, except `-ENOMEDIUM` is downgraded to an informational message.
- The no-media path still returns `-EIO` after closing the VSI. This is a behavioral detail that may surprise callers because the log says the link reconfig is skipped.
- `ice_features_check()` relies on SKB header pointers and lengths being coherent. If an encapsulated SKB has unusual header pointer ordering not covered by the GRE/UDP-tunnel guard, offload may be left enabled or disabled based on geometry assumptions in this callback.
- The descriptor checks require even lengths as well as maximum sizes. This preserves hardware descriptor encoding invariants, but any future hardware/layout change must update both the constants and this validator.
- Clearing `NETIF_F_CSUM_MASK` and `NETIF_F_GSO_MASK` at `out_rm_features` disables both checksum and segmentation offload for the packet, even if only one specific length failed.
- Safe-mode and normal ops must stay aligned with the setup logic that chooses between them. Missing callbacks in safe mode are part of the reduced-capability contract, not accidental omissions.
- The operation table is an integration hotspot: callback signatures are kernel ABI contracts, and assigning an incompatible function or omitting a needed feature callback can cause runtime networking regressions rather than local compile errors.

## Unresolved Cross-Chunk References

- Lines before 9671 contain `ice_open()` and `ice_open_internal()`, which provide the lifecycle counterpart to `ice_stop()` and establish assumptions about PHY enablement, link state, and VSI opening.
- The full implementation of `ice_phy_cfg()` is earlier in this source file and is needed to resolve all link-down-on-close failure modes.
- The implementation of `ice_vsi_close()` is in `ice_lib.c`; this chunk only shows its caller-side sequencing.
- The netdev setup path around `ice_set_ops()` outside this chunk decides whether `ice_netdev_safe_mode_ops` or `ice_netdev_ops` is installed and also installs related ethtool, UDP tunnel, and XDP metadata hooks.
- Feature setup and normalization are split across `ice_set_netdev_features()`, `ice_fix_features()`, and `ice_set_features()` in other ranges, so this chunk cannot fully describe the driver's offload feature lifecycle.
- Many callbacks referenced by `ice_netdev_ops` are defined in other chunks/files. Their ordering and interaction with SR-IOV, switchdev, TC, XDP, AF_XDP, RFS, VLAN, and PTP behavior must be resolved from those implementations.
- The subfunction netdev ops in `ice_sf_eth.c` reuse `ice_stop()` but have a different operation table, so SF-specific lifecycle behavior is only partially visible here.
