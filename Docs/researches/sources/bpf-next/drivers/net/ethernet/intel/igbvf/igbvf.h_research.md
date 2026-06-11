# Research: sources/bpf-next/drivers/net/ethernet/intel/igbvf/igbvf.h

Source group: `group-002515-f4fa8c11772b`
Grouped report: `Docs/researches/groups/group-002515-f4fa8c11772b_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/igbvf.h`
- Purpose: primary internal header for the VF driver. It defines adapter/ring/buffer structures, queue sizes, ITR constants, state bits, and cross-file function declarations.
- Important symbols/config: `struct igbvf_ring`, `struct igbvf_adapter`, `struct igbvf_buffer`, `enum igbvf_state_t`, queue/ring size bounds, RX thresholds, and feature flags like `IGBVF_FLAG_RX_CSUM_DISABLED`.
- Dependencies/integration role: bridges the Linux netdev side with the low-level `vf.h` hardware model. Almost every C file in `igbvf/` depends on these layouts and constants.
- Risks/study notes: structure layout is significant for cacheline placement (`tx_ring` aligned), ethtool stat offset tables, and resource lifecycle assumptions; only one TX and one RX ring appear to be actively used in the visible code despite some fields being written as arrays.
