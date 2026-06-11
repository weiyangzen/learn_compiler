# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf_lib.c

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf_lib.c`
- Shared VF ring and MSI-X configuration logic. It programs VF IVAR/EITR, RSS state, descriptor rings, and unicast filter propagation to the PF.
- Key routines: `wx_configure_msix_vf`, `wx_write_uc_addr_list_vf`, `wx_configure_tx_vf`, `wx_setup_vfmrqc_vf`, `wx_configure_rx_ring_vf`.
- Depends on VF register macros from `wx_vf.h`, ring state in `struct wx_ring`, PCIe capability helpers, and generic queue helpers like `wx_disable_rx_queue`, `wx_alloc_rx_buffers`.
- Risks/study notes: RSS seed/RETA are always regenerated on setup; RX ring config enables RSC and optional descriptor merge based on PF-advertised flags, so feature mismatches with silicon are worth checking. Error handling for UC address programming ignores per-address failures.
