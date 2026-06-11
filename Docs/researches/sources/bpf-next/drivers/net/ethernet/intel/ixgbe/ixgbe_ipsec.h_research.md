# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_ipsec.h

Source group: `group-002521-f5c15a2af1e1`
Grouped report: `Docs/researches/groups/group-002521-f5c15a2af1e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_ipsec.h`
- Purpose: constants and in-memory table layouts backing ixgbe IPsec offload.
- Important symbols/configuration:
  - Capacity constants: `IXGBE_IPSEC_MAX_SA_COUNT` = 1024, `IXGBE_IPSEC_MAX_RX_IP_COUNT` = 128.
  - Offload-handle partitioning: Rx base index `0`, Tx base index `1024`.
  - Authentication size constant `IXGBE_IPSEC_AUTH_BITS` = 128.
  - Register bit encodings for SA/Rx table access and Rx mode flags: `IXGBE_RXTXIDX_*`, `IXGBE_RXMOD_*`, `IXGBE_RXTXMOD_VF`.
  - `enum ixgbe_ipsec_tbl_sel` selects Rx IP/SPI/key tables.
- Key types:
  - `struct rx_sa` stores XFRM pointer, address, key/salt, hardware mode bits, IP-table index, usage/decrypt flags, and VF owner.
  - `struct rx_ip_sa` is a deduplicated destination-address slot with reference count.
  - `struct tx_sa` stores XFRM pointer, key/salt, mode/encrypt flags, and VF owner.
  - `struct ixgbe_ipsec_tx_data` carries descriptor-build outputs for Tx path.
  - `struct ixgbe_ipsec` is the adapter-global container with counters, dynamically allocated tables, and a 10-bit hash table for Rx SA lookup.
  - `struct sa_mbx_msg` defines VF mailbox payload layout.
- Dependencies: relies on kernel/XFRM types like `struct xfrm_state`, `DECLARE_HASHTABLE`, `struct hlist_node`, and networking endian types.
- Integration role: shared contract between `ixgbe_ipsec.c`, mailbox/VF control code, and Tx/Rx datapath code.
- Risks/study notes:
  - Table sizes are large enough that allocation failure is realistic on constrained systems; `ixgbe_init_ipsec_offload()` handles this dynamically.
  - `struct sa_mbx_msg` ABI matters for PF/VF communication; field order and widths are fixed by mailbox consumers/producers.
