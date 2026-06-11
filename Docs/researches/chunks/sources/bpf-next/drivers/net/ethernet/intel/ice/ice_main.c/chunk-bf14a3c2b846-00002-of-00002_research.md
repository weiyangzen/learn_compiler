## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_main.c`

Partial chunk covers netdev shutdown behavior, transmit offload validation, and `net_device_ops` registration for Intel `ice`.

Purpose:
- `ice_stop()` implements `.ndo_stop`, closing a VSI-backed netdev while respecting PF reset state and optional “link down on close” behavior.
- `ice_features_check()` implements `.ndo_features_check`, pruning checksum/GSO offloads when packet header layout exceeds hardware descriptor limits.
- `ice_netdev_safe_mode_ops` and `ice_netdev_ops` wire driver functions into Linux networking core callbacks.

Important symbols/configuration:
- `ice_stop(struct net_device *netdev)`
  - Retrieves `ice_netdev_priv`, `ice_vsi`, and `ice_pf`.
  - Rejects stop during reset via `ice_is_reset_in_progress(pf->state)` with `-EBUSY`.
  - If `ICE_FLAG_LINK_DOWN_ON_CLOSE_ENA` is set, calls `ice_phy_cfg(vsi, false)` before closing.
  - Treats link reconfiguration failure as `-EIO`, after still calling `ice_vsi_close(vsi)`.
- `ice_features_check(struct sk_buff *skb, ..., netdev_features_t features)`
  - Only acts when `skb->ip_summed == CHECKSUM_PARTIAL`.
  - Removes GSO if `gso_size < ICE_TXD_CTX_MIN_MSS`.
  - Validates MAC, IP, outer L4 tunnel, and inner IP header lengths against descriptor limits:
    - `ICE_TXD_MACLEN_MAX`
    - `ICE_TXD_IPLEN_MAX`
    - `ICE_TXD_L4LEN_MAX`
  - Also rejects odd header lengths using `len & 0x1`.
  - On invalid layout, clears `NETIF_F_CSUM_MASK | NETIF_F_GSO_MASK`.
- `ice_netdev_safe_mode_ops`
  - Minimal operation table: open/stop/xmit/MAC/MTU/stats/timeout plus safe-mode XDP hook.
- `ice_netdev_ops`
  - Full operation table including queue selection, feature negotiation, SR-IOV VF controls, VLAN, TC, bridge/FDB, XDP, AF_XDP wakeup, and PTP timestamp get/set.
  - `CONFIG_RFS_ACCEL` conditionally enables `.ndo_rx_flow_steer`.

Dependencies visible:
- Linux networking core types/APIs: `struct net_device`, `struct sk_buff`, `net_device_ops`, `netdev_features_t`, `skb_is_gso`, `skb_shinfo`, header offset helpers, `NETIF_F_*`, `SKB_GSO_*`.
- Driver-local objects/functions: `ice_netdev_priv`, `ice_vsi`, `ice_pf`, `ice_phy_cfg`, `ice_vsi_close`, `ice_open`, `ice_start_xmit`, XDP/PTP/VF/VLAN/bridge helpers.
- Kernel bit/flag helpers: `test_bit`, reset-state checking.

Integration role:
- This chunk is the boundary between the kernel netdev subsystem and the `ice` driver implementation.
- `ice_features_check()` protects the TX path by disabling unsupported offloads before packets reach hardware descriptor programming.
- The ops tables define which features are available in safe mode versus normal mode, affecting runtime behavior exposed to the network stack.

Risks:
- `ice_stop()` comment says “Returns success only - not allowed to fail”, but the implementation can return `-EBUSY` and `-EIO`; callers or documentation may be out of sync.
- Link-down-on-close failure closes the VSI anyway, but reports failure. That mixed state may matter to upper layers expecting stop semantics.
- Header length checks rely on skb header pointer correctness, especially for encapsulated/GSO tunnel frames.
- Odd header lengths disable checksum/GSO, which is likely hardware-driven but can surprise performance-sensitive paths.
- Safe mode lacks many ops from normal mode; behavior differences should be considered when debugging missing features.

Study notes:
- Compare hardware TX descriptor encoding with `ICE_TXD_*_MAX` constants to understand why even lengths and limits are enforced.
- Trace how `ICE_FLAG_LINK_DOWN_ON_CLOSE_ENA` is set to understand when `ndo_stop` changes physical link state.
- Follow `.ndo_bpf`, `.ndo_xdp_xmit`, and `.ndo_xsk_wakeup` registrations to study XDP/AF_XDP integration.
- Review feature negotiation flow across `.ndo_features_check`, `.ndo_fix_features`, and `.ndo_set_features`; this chunk shows only the per-packet validation piece.
