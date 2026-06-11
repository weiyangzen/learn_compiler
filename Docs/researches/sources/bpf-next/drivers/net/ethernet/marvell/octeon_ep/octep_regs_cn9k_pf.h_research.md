# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_regs_cn9k_pf.h

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_regs_cn9k_pf.h`
Purpose: CN9K/CN93 PF register map and bit definitions. Key symbols/config: queue CSR address macros (`CN93_SDP_R_IN_*`, `CN93_SDP_R_OUT_*`), mailbox and interrupt registers, SR-IOV/ring mapping helpers, firmware status bits, and helper `cn9k_pemx_pfx_csx_pfcfgx()` for indirect PCIe config-space addressing. Dependencies/integration: intended for chip-specific PF setup/reset/interrupt code not shown here, and its offsets directly drive MMIO accesses in this driver family. Risks/study notes: this file is effectively binary-tooling ABI; one visible concern is `CN93_SDP_IN_RING_TB_MAP()` referencing `CN93_SDP_N_RING_TB_MAP_START`, which is not defined in the snippet.
