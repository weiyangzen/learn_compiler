# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_vec.c

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_vec.c`
- Purpose: NAPI/IRQ aggregation layer that groups one TX ring and one RX ring per traffic class into a vector bound to one interrupt/CPU affinity target.
- Important symbols/config: private `struct aq_vec_s`; `aq_vec_poll`; allocation/init/start/stop/deinit/free helpers; ISR entrypoints `aq_vec_isr` and `aq_vec_isr_legacy`; stats export `aq_vec_get_sw_stats`.
- Dependencies/integration: owns per-vector ring pairs built on `aq_ring_*`; uses hardware ops for head updates/start/stop/IRQ masking; allocated from NIC registration/startup code and optionally wired to affinity hints by PCI code.
- Risks/study notes: `ring[AQ_CFG_TCS_MAX][2]` stores TX/RX by convention via `AQ_VEC_TX_ID`/`AQ_VEC_RX_ID`; poll budget is shared across all TCs on a vector; legacy INTx path reads a global IRQ status and conditionally re-enables interrupts, so masking behavior differs from MSI/MSI-X.
