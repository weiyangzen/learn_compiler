# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_ipsec.c

Source group: `group-002521-f5c15a2af1e1`
Grouped report: `Docs/researches/groups/group-002521-f5c15a2af1e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_ipsec.c`
- Purpose: hardware IPsec offload support for ixgbe, covering SA programming, RX/TX packet integration, engine lifecycle, reset restore, and VF mailbox-assisted SA management.
- Important symbols/configuration:
  - `IXGBE_IPSEC_KEY_BITS` is 160, meaning 128-bit AES key plus 32-bit salt.
  - Only `rfc4106(gcm(aes))` is accepted (`aes_gcm_name`).
  - Offload is limited to transport mode and `XFRM_DEV_OFFLOAD_CRYPTO`.
- Hardware programming helpers:
  - `ixgbe_ipsec_set_tx_sa()`, `ixgbe_ipsec_set_rx_sa()`, `ixgbe_ipsec_set_rx_ip()`, and `ixgbe_ipsec_set_rx_item()` write hardware security tables/registers.
  - `ixgbe_ipsec_clear_hw_tables()` scrubs Rx/Tx SA and Rx IP tables after reset or init.
  - `ixgbe_ipsec_stop_data()`, `ixgbe_ipsec_stop_engine()`, and `ixgbe_ipsec_start_engine()` manage secure datapath quiesce/restart, including loopback tricks when link is down.
- Software SA management:
  - `ixgbe_ipsec_add_sa()` validates XFRM state, parses keys, allocates Rx/Tx SA slots, shares/deduplicates Rx destination IP table entries, programs hardware, stores `offload_handle`, and enables the engine on first use.
  - `ixgbe_ipsec_del_sa()` clears hardware/software state, manages Rx IP table reference counts, removes Rx hash entries, and shuts down the engine when the last SA disappears.
  - `ixgbe_ipsec_find_rx_state()` uses `rx_sa_list` hash lookup keyed by SPI, then matches address/protocol.
- Packet path integration:
  - `ixgbe_ipsec_tx()` converts Tx XFRM state into descriptor flags and trailer length hints for ESP.
  - `ixgbe_ipsec_rx()` inspects descriptor packet type bits, locates ESP/AH headers, resolves matching Rx state, and marks the skb as crypto-complete via secpath/xfrm offload metadata.
- VF support:
  - `ixgbe_ipsec_vf_add_sa()` fabricates a minimal `xfrm_state` from mailbox data, restricts usage to trusted VFs with IPsec enabled, currently blocks VF Tx requests, and annotates SA entries with `VF` ownership.
  - `ixgbe_ipsec_vf_del_sa()` validates VF ownership before deleting and freeing fabricated state.
  - `ixgbe_ipsec_vf_clear()` bulk-removes VF-owned SAs.
- Dependencies:
  - Kernel networking/XFRM/IPsec types: `xfrm_state`, `xfrmdev_ops`, `sec_path`, ESP/AH headers, skb helpers.
  - ixgbe register macros and device state from `ixgbe.h`.
  - Bridge mode constants from `<linux/if_bridge.h>`.
- Integration role:
  - Hooks into netdev XFRM offload through `adapter->netdev->xfrmdev_ops = &ixgbe_xfrmdev_ops`.
  - Works with reset handling via `ixgbe_ipsec_restore()`.
  - Cooperates with SR-IOV/VF control plane using mailbox messages and `IXGBE_RXTXMOD_VF` tagging.
- Risks:
  - `ixgbe_ipsec_add_sa()` is called with `extack == NULL` from VF flow, but it unconditionally uses `NL_SET_ERR_MSG_MOD`; whether that is safe depends on macro semantics outside this file.
  - Concurrency expectations are not documented here; SA table mutation, hash insertion/removal, and hardware programming appear to assume external serialization.
  - `ixgbe_ipsec_parse_proto_keys()` reads `((u32 *)key_data)[4]`; alignment is assumed.
  - VF add allocates synthetic `xfrm_state`/AEAD objects and later frees only the outer `xs` in `ixgbe_ipsec_vf_del_sa`; the embedded `xs->aead` is freed on add failure, but not explicitly on delete in this file.
- Study notes:
  - Rx IP addresses are not one-to-one with SAs; the dedicated `ip_tbl` plus `ref_cnt` is important to understand hardware table pressure.
  - Hardware supports both AH and ESP matching, but encryption/decryption behavior is really tailored around ESP + AES-GCM.
  - `ixgbe_init_ipsec_offload()` only advertises support if both Rx and Tx offload-disable bits are clear, then pre-cleans the engine but does not start it until first SA is installed.
