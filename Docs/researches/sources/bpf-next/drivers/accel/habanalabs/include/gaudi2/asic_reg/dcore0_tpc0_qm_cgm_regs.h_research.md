# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_qm_cgm_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_qm_cgm_regs.h`
- Purpose: tiny clock-gating manager register map for the TPC0 queue manager.
- Important symbols: `CFG`, `STS`, and `CFG1`.
- Dependencies/integration: likely controls and reports clock-gating policy for the QM block and is used during power-management or bring-up flows.
- Risks/study notes: minimal naming means semantics are opaque without field masks or spec text; writes here can affect liveness if clocks are disabled at the wrong time.
