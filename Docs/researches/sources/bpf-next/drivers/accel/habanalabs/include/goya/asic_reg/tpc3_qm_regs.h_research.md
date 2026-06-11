# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc3_qm_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc3_qm_regs.h`
Auto-generated MMIO register map for the `TPC3_QM` queue manager block (`Prototype: QMAN`); it exposes global config/error/status registers, producer queue (`PQ_*`), completion queue (`CQ_*`), command processor message/LDMA/fence registers, and debug buffer reads. Dependencies are only C preprocessor inclusion plus whatever driver code performs MMIO on these offsets; integration-wise this is the address authority for TPC3 queue submission/completion plumbing. Risks/study notes: no bitfields or types are documented here, so semantic meaning must come from call sites or specs; register naming symmetry with other `TPCx_QM` headers suggests generated per-instance offsets.
