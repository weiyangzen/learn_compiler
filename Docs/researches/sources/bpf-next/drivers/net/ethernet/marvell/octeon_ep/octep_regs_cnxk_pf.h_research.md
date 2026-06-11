# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_regs_cnxk_pf.h

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_regs_cnxk_pf.h`
Purpose: CNXK PF register map parallel to the CN9K header, with CNXK-specific offsets and fields. Key symbols/config: `CNXK_SDP_R_IN_*`, `CNXK_SDP_R_OUT_*`, OQ watermark register support, mailbox/interrupt ranges, firmware status constants, and `CNXK_PEMX_PFX_CSX_PFCFGX()` for indirect config addressing. Dependencies/integration: consumed by CNXK-specific PF setup code to program queue rings, interrupts, mailboxes, and backpressure. Risks/study notes: same ABI sensitivity as the CN9K header; `CNXK_SDP_IN_RING_TB_MAP()` also references an undefined `CNXK_SDP_N_RING_TB_MAP_START` in this snippet.
