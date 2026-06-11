# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/ipsec.h

Source group: `group-002524-c82ee57f3ed2`
Grouped report: `Docs/researches/groups/group-002524-c82ee57f3ed2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/ipsec.h`
- Purpose: data structures and constants for VF IPsec offload state.
- Important symbols/configuration: table sizing and handle partitioning via `IXGBE_IPSEC_MAX_SA_COUNT`, `IXGBE_IPSEC_BASE_RX_INDEX`, `IXGBE_IPSEC_BASE_TX_INDEX`; RX mode flags `IXGBE_RXMOD_*`; per-SA structs `rx_sa` and `tx_sa`; transmit helper `ixgbevf_ipsec_tx_data`; top-level `ixgbevf_ipsec` with RX/TX counts, SA tables, and `DECLARE_HASHTABLE(rx_sa_list, 10)`; PF mailbox payload struct `sa_mbx_msg`.
- Dependencies: relies on XFRM types, kernel hash lists, and is included by `ixgbevf.h`.
- Integration role: shared schema for both control-plane mailbox programming and data-plane RX/TX helper logic.
- Risks: `sa_mbx_msg` layout is effectively an ABI with the PF mailbox consumer; table sizes and base-index math must remain aligned with `ipsec.c`.
- Study notes: this header defines the software model of VF IPsec state; it is the easiest entry point before reading the implementation.
