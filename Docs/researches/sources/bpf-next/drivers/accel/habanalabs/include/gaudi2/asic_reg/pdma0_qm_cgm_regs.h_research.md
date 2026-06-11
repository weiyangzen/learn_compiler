# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_cgm_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_cgm_regs.h`
Purpose: auto-generated clock-gating register map for PDMA0 queue manager.

Important symbols/configuration: only `CFG`, `STS`, `CFG1`.

Dependencies: lightweight companion to the PDMA QM functional block.

Integration role: used to inspect or tune QMAN clock-gating for PDMA traffic.

Risks: limited visibility here; field semantics are absent in this subset.

Study notes: functionally analogous to `nic0_qm0_cgm_regs.h`, reinforcing the common QMAN block structure across engines.
