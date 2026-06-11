# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net.h

Source group: `group-002605-00f3d1f809ed`
Grouped report: `Docs/researches/groups/group-002605-00f3d1f809ed_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net.h`
- Purpose: primary netdev/datapath header defining common ring/vector/device structures, queue-controller accessors, RX/TX descriptor formats, metadata parse structures, and many inline helpers used by both NFD3 and NFDK paths.
- Important symbols/config: `struct nfp_net_tx_ring`, `nfp_net_rx_ring`, `nfp_net_r_vector`, `nfp_net_dp`, `nfp_net`; descriptor flag macros (`PCIE_DESC_RX_*`), queue macros (`D_IDX`, `nfp_qcp_*`), BAR accessors (`nn_readl` etc.), and function prototypes for reconfig, ring handling, TLS/IPsec/XDP, and debugfs.
- Integration/risk notes: almost every file in this subset depends on it. Study notes are the separation between PF-wide `nfp_pf` and vNIC-wide `nfp_net`, the free-running ring pointers plus masked indices, and the mixed ctrl-vNIC/data-vNIC behavior embedded in shared structs.
