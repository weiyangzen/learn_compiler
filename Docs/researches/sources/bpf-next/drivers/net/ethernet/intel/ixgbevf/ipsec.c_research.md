# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/ipsec.c

Source group: `group-002524-c82ee57f3ed2`
Grouped report: `Docs/researches/groups/group-002524-c82ee57f3ed2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/ipsec.c`
- Purpose: VF-side IPsec offload management layered on PF mailbox support, plus Tx/Rx data-path helpers for ESP/AH packets.
- Important symbols/configuration: `ixgbevf_ipsec_set_pf_sa` and `ixgbevf_ipsec_del_pf_sa` are the PF mailbox control path; `ixgbevf_ipsec_restore` replays software SA tables after reset; `ixgbevf_ipsec_find_empty_idx` and `ixgbevf_ipsec_find_rx_state` manage local SA storage and inbound lookup; `ixgbevf_ipsec_parse_proto_keys` only accepts `rfc4106(gcm(aes))` with `IXGBE_IPSEC_AUTH_BITS` authentication and up to 128-bit key plus 32-bit salt; `ixgbevf_ipsec_add_sa`/`del_sa` implement `xfrmdev_ops`; `ixgbevf_ipsec_tx` annotates TX context data and trailer length; `ixgbevf_ipsec_rx` decodes descriptor packet types and attaches `xfrm_state`/`xfrm_offload` to the skb; `ixgbevf_init_ipsec_offload` enables netdev features and allocates SA tables.
- Dependencies: integrates with kernel XFRM/IPsec APIs, crypto AEAD metadata, and the VF mailbox path exposed by the PF. It uses structures from `ipsec.h` and adapter fields from `ixgbevf.h`.
- Integration role: bridges Linux XFRM state management to PF-programmed hardware offload while keeping VF-local software tables for reset recovery and RX lookup.
- Risks: PF/VF contract is implicit in mailbox message layout and return semantics; inbound lookup uses RCU/hash tables and must stay synchronized with SA deletion; `offload_handle` encoding is split between RX and TX table bases; algorithm support is intentionally narrow and rejects many valid XFRM configurations.
- Study notes: read together with `ipsec.h`. The control plane is mailbox-driven; the data plane only consumes the stored SA metadata and descriptor packet-type bits.
