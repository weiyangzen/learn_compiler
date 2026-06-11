# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_qm_axuser_nonsecured_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_qm_axuser_nonsecured_regs.h`
- Purpose: AXUSER programming surface for non-secured QMAN transactions.
- Important symbols: same AXUSER schema as other blocks: `HB_*`, `E2E_COORD`, read/write override pairs, and `LB_*`.
- Dependencies/integration: lets the queue manager emit non-secure traffic with programmable ASID, snoop/order, QoS, and override metadata; likely used alongside QMAN global config.
- Risks/study notes: “NONSECURED” makes access-class mistakes more damaging; only addresses are exposed, so software must know which fields are legal in secure vs non-secure modes.
