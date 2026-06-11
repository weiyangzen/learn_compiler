# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-sgmii-qdf2432.c

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-sgmii-qdf2432.c`
Purpose: QDF2432-specific SGMII v2 init, structurally parallel to QDF2400 but with different lane register offsets and tuning values. Important symbols are `sgmii_laned`, `physical_coding_sublayer_programming`, and `emac_sgmii_init_qdf2432()`. Integration and dependencies match QDF2400: invoked through `sgmii_ops`, requires both common PCS MMIO and per-lane digital MMIO, and uses shared v2 constants from `emac.h`. Risks/study notes: the tables differ in band/lane/CDR parameters and `RX_MISC_CNTRL0`; this file is effectively a silicon-revision tuning blob, so any porting effort should diff table contents before touching control flow.
